---
title: Building a Storefront Page Builder with a Component Plugin System
date: 2026-12-18
description: "How a multi-tenant commerce platform handled drag-and-drop page building by treating sections as packages, isolating server/client rendering, and publishing a React SDK."
author: Kumar Saptam
tags:
- backend
- web-development
- technology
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

# Building a Storefront Page Builder with a Component Plugin System

The hardest part of the commerce platform was not the product APIs or the multi-tenant database. It was the page builder and the component system behind it.

Merchants need to drag sections around, edit content, switch themes, and publish without touching code. Same sections also render on the live storefront with server-side rendering, real product data, and interactive client components. So the editor and the storefront have to share one component model. There is no clean way around that.

## The model

The Go backend models the builder directly. No giant JSON blob for everything.

- A `Page` belongs to a store and has many sections.
- A `Section` holds components. Component data is stored per responsive breakpoint.
- A `Template` groups pages and can be assigned to a page.
- A `SectionCategory` groups sections for the editor palette.
- Components, templates, and categories are scoped to a store.

The API then has real operations. Create templates. Assign pages. Reorder sections. Update responsive data. Manage categories. Move pages through draft and publish. The backend runs on Go with PostgreSQL, a Redis-compatible cache, MinIO, and Meilisearch. Swagger docs come from the build, so the editor and the SDK use the same contract.

Why model all that instead of storing HTML per page? Because the same page has to be edited, previewed, published, re-rendered, and themed later. If the stored value is only HTML, the editor cannot reorder a section or swap a component without reparsing the page. Structured entities make the editor operations small and predictable.

Draft and publish are separate too. Merchants should not edit the live page directly. They change a draft, check the preview, then publish. That gives the editor a safe place to fail.

## Plugins instead of hardcoded blocks

The interesting part was how components get into the builder.

We treated components as packages. A component package exports a React component and its config schema. The builder registers the package, lets the merchant place it in a section, edit props, and bind content. The component can hook into callbacks and read server-side or client-side data through the SDK.

Why bother? What if a product grid needs products? It needs products. A cart badge needs client state. A promo section might need a server callback to fetch CMS content. If every component reaches into one global store, the builder becomes a giant switch statement. So the component declares what it needs in the package contract, and the runtime supplies it.

The backend follows the same shape. `Component` has a config array and belongs to a store. Sections and pages reference components through templates. The theme app discovers sections and templates with registry scripts. Preview routes render one section at a time so we can generate screenshots before a change reaches a merchant page.

The registry scripts were a small but useful piece. Without them, the theme app would need a manual list of every section and template. With them, the build scans the section folders, generates a registry, and the preview tooling can test section paths. Adding a section became a package change, not a builder change.

## Server and client boundary

The React SDK is where SSR and interactivity collided.

React context only works in client components. So we split the SDK into explicit entry points: `storefront-sdk/server`, `storefront-sdk/client`, `storefront-sdk/hooks`, `storefront-sdk/actions`, and `storefront-sdk/shared`. The server entry exports a provider without context. The client boundary sets up config context, Redux, and the query provider. A server component fetches a snapshot with `createSSRSnapshot`, passes it as props, and hands only interactive parts to a client boundary.

```tsx
const snapshot = await createSSRSnapshot({
  config: { storeId: "my-store" },
  includeProducts: true,
});

<UnifiedServerProvider config={{ storeId: "my-store" }} initialData={snapshot}>
  <StaticProductList products={snapshot.products?.data} />
  <StorefrontClientBoundary config={{ storeId: "my-store" }} initialData={snapshot}>
    <InteractiveProductGrid />
  </StorefrontClientBoundary>
</UnifiedServerProvider>
```

Why split it? Server components render markup without shipping context code to the browser. Client components inside the boundary get config, initial data, and route context. Universal components use the optional hook and fall back to props when no provider exists. It keeps client JS small and the data flow obvious.

The first version used one server provider with context. That failed as soon as it rendered in a server component. The split is not fancy architecture. It is the minimum needed to stop React context from leaking into server rendering.

## What else is in the SDK

The SDK covers more than pages. Typed services for auth, cart, products, collections, orders, customers, reviews, search, shipping, wishlist, and assets. Redux Toolkit and redux-saga handle client state, with TanStack Query available too. There is a request queue, fake-data mode for dev, and tenant-aware server clients. The theme repo holds multiple visual themes in one structure, with sections, templates, previews, and generated registries.

Fake-data mode mattered for theme work. A theme developer should be able to render a product page without a live store. Test mode can use a fake token and store ID, and the server returns fake data. That kept theme iteration separate from backend data.

## What I would tell someone building a page builder

Keep the component contract explicit. Do not let components import builder internals. If they do, every change in the editor becomes a breaking change in themes. The registry and config schema are the boundary. Treat them like an API.

Make the SSR boundary visible in package exports. Do not hide it behind one universal entry point. Split server and client entry points because React context fails on the server and because it forces you to decide what ships to the browser.

Version the component packages. Do not expect all themes to update at the same time. Each package has its own config and preview route, so a broken section fails in isolation instead of breaking every storefront.

Serve draft and publish separately. Do not write directly to the live page when someone edits. Drafts and publishing let you validate a section and take a preview screenshot before merchants see it.

Test sections through preview routes. Do not wait until a full storefront build to find a broken section. One section preview plus one screenshot catches most layout and prop config mistakes early.

I feel the main lesson is that a drag-and-drop editor is an integration problem. The UI is visible. The real work sits in the contracts between the editor, component packages, backend models, and SSR runtime. Once those contracts were explicit, adding a section stopped meaning editing the builder itself.
