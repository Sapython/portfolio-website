---
title: Sitemaps, ISR Cache, and Cheaper Distances on a Large Travel Site
date: 2026-12-18
description: "How a travel booking site cut deployment pain, sitemap cost, and maps API spend while keeping page distance and fare calculations honest."
author: Kumar Saptam
tags:
- web-development
- devops
- backend
featured: false
social: [
    {
        icon: "ri-twitter-fill",
        path: "https://twitter.com/kumar_saptam",
    },
    {
        icon: "ri-linkedin-fill",
        path: "https://www.linkedin.com/in/kumar-saptam/",
    },
    {
        icon: "ri-github-fill",
        path: "https://github.com/sapython",
    }
]
---

# Sitemaps, ISR Cache, and Cheaper Distances on a Large Travel Site

A travel site with routes, locations, tours, categories, taxis, and blog pages generates a lot of URLs. Ours generated enough that deployment became painful and sitemap generation was annoying. The maps API bill was the third problem.

The site is Astro with a Strapi CMS. The useful fixes were in caching, sitemap generation, and route distance calculation.

## Cache

Redis is the shared ISR cache with a deployment generation ID. A deploy creates a new generation and keeps the previous one. Old cached pages do not vanish the second a new container starts. There is an in-process memory cache with a size limit too. If Redis is slow or unavailable, the process still serves cached pages instead of rendering every request.

Compression happens when the page is stored, not on every request. Each entry keeps Brotli and gzip copies. Headers use `stale-while-revalidate`, so a stale page can be served while the fresh copy renders.

Why generations? A deploy changes code. Cached HTML from the previous build may no longer match the new routes or components. Deleting the whole cache on deploy causes a traffic spike of cold renders. Keeping current plus previous gives new containers a valid cache while old containers finish draining.

Why the in-memory fallback? Redis is a network dependency. If it is slow, every request pays the Redis wait and then renders. The local copy handles the hot pages when Redis is down or not configured. It is not a full replacement, just a guard against render stampedes.

Images follow the same idea. Astro proxies image requests through an imgproxy-compatible service and stores derivatives in a separate S3-compatible bucket. Repeated transforms are not recomputed for every visitor. Diagnostics log whether a request used the derivative path or a direct source fetch, with trace IDs, without logging credentials or full image URLs.

## Sitemap

The sitemap script does not crawl the built HTML. It discovers URLs from CMS slugs and the route structure, then writes them into SQLite.

Each row tracks the URL, its CMS `lastmod`, and a source `lastmod` from git. The effective `lastmod` is the later one. Missing URLs stay in the table by default. `--prune` is the explicit way to deactivate old records.

Output is split by priority:

- `sitemap-high.xml`: home, tours, locations, tour and location listings, category first pages.
- `sitemap-medium.xml`: secondary CMS products, blog, activity, luxury, taxi pages, standard listings.
- `sitemap-low.xml`: long-tail canonical taxi routes and taxi group pages.

Master sitemap lists high first, then medium, then low. Submit the important shard first and add the long tail later. Each CMS GraphQL attempt logs operation, request ID, token presence, HTTP status, and duration. Token values are never logged. If a sitemap build fails, the request ID lets you match it against CMS logs.

Why SQLite? The sitemap is a build artifact with thousands of rows. Rebuilding from scratch every time is expensive and loses history. Upserting into a local database lets you keep rows, compare `lastmod`, and prune only when asked. It also keeps the generator separate from the HTTP server.

Why not crawl? The site already knows every CMS collection and route pattern. Crawling would be slower, would hit the site from the outside, and would miss pages that render client-side or require a longer render. Discovery from data is more deterministic.

## Distance

Route distance used to call a maps API and cost money on every view. Now a pure module decides the billable distance for a route.

Road distance comes from an OSRM-compatible driving endpoint, fetched by a backfill job and cached per location pair in the CMS. Never fetched during a page view. If no routed distance exists, the code falls back to great-circle Haversine and marks it approximate.

Two rules keep it honest:

- A stored road distance must pass a sanity check against straight-line distance. Cannot be shorter than the straight line. Cannot be more than twice the straight line, with small slack for rounded short trips.
- The number shown to the customer and the number used for billing are the same whole number.

```js
export function fareForDistance(distanceKm, perKmRate, multiplier = 1.3, minimumFare = 0) {
  const km = Number(distanceKm);
  const rate = Number(perKmRate);
  if (!(km > 0) || !(rate > 0)) return undefined;
  return Math.ceil(Math.max(km * rate * multiplier, Number(minimumFare) || 0) / 50) * 50;
}
```

The old route table had a fixed detour multiplier. That is gone. The multiplier applies to the fare, not the distance. The number on the page should not pretend to be road kilometres when it is not.

The module is pure. Pages, scripts, and tests import the same functions. `pickBillableDistance` chooses one number and returns whether it is road or approximate. `checkStoredDistance` flags impossible road values. `parseOsrmRoute` turns a route response into kilometres and duration. Because it is plain JS with JSDoc, Node scripts can import it without a TypeScript loader.

Aliases matter too. Place slugs can have alternate names. The module folds aliases into a canonical pair key, so the same route is not cached twice under two names.

## What I would tell someone doing this

Generate sitemaps from data. Do not crawl your own built HTML. You already know the CMS slugs and routes. Crawling is slower and misses pages.

Shard by priority. Do not submit one giant sitemap and hope search engines figure out what matters. High value pages first, long tail last.

Log sitemap CMS requests with IDs. Do not log tokens. When a build fails you need to know which CMS call failed and whether it reached the CMS.

Cache route distances, not map calls per view. Do not pay per page view for a number that changes rarely. Fetch in a backfill job and store in the CMS.

Do not show Haversine as road distance. Straight-line distance is not road distance. Label it approximate if you use it as fallback.

Keep shown km and billed km the same. Do not display one number and calculate fare from another.

Test the distance sanity checks. A road distance shorter than the straight line should fail. A distance more than twice the straight line should fail. Rounding should not trip short trips.

The design choice was separating where a number comes from from how it is shown. Road distance, approximate distance, fare, and rendering sit in separate layers. That makes cost and failure modes easier to reason about.
