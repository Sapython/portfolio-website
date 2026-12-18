---
title: Live Gold Pricing for a Jewelry Storefront
date: 2026-12-18
description: "How a jewelry commerce app calculated product prices from metal purity, pushed live rate changes, and generated consistent price charts."
author: Kumar Saptam
tags:
- web-development
- backend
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

# Live Gold Pricing for a Jewelry Storefront

Gold jewelry pricing is not one multiplication. Same design can exist in 24K, 22K, 18K, and 14K. A product has metal, weight, purity, stone or making charges, and a display price that changes when the metal rate changes.

Angular and Firebase. The hard parts were calculating prices correctly, updating them live, and generating price charts from the metal structure.

## Purity as a ratio

First problem was representation. Gold purity can be a ratio, not a fixed string. We used 100, 92, 76, and 60 for 24K through 14K.

Converting from one purity to another is a lookup, not a guess:

```ts
goldSizeRates = [
  { fromRatio: 100, toRatio: 92, rate: 0.94 },
  { fromRatio: 100, toRatio: 76, rate: 0.83 },
  { fromRatio: 100, toRatio: 60, rate: 0.72 },
  { fromRatio: 92, toRatio: 100, rate: 1.08 },
  { fromRatio: 76, toRatio: 60, rate: 0.851064 },
];
```

Every variant carries material, purity, and size. Admin edits materials and variants in Firestore. The Angular service keeps a live list of materials and flattened variants. A `Subject` publishes variant updates to the product and price components.

The data model is material first, then variant. A material has a list of variants. The service subscribes with `collectionData` to the materials collection, flattens variants into one list, and emits the updated list. That way product pages and admin widgets listen to one stream instead of querying Firestore per product.

Fine in one browser session. Hard part was making rate updates incremental and consistent.

## Incremental updates

Naive version recalculates the whole catalog when gold rate changes. Slow, rounding differences between screens, charts jump.

Instead, price changes go through a pub/sub handler. New rate arrives, handler emits change. Workers consume the rate change and write predictable pricing structures for affected products and variants. Client gets only changed values and updates affected UI.

Why workers? Let's say a rate changes while ten customers have product pages open. If every browser recalculates the whole catalog, each one may round slightly differently, hit different cached data, and render a different price for the same item. The server side should produce the price rows once. The client reads the result.

Predictable means same input rate and same variant always produce the same price. Workers do not each invent their own formula. Price breakup shows the calculation in a consistent shape: metal value, purity conversion, other additions.

Daily price update is explicit too. A document keyed by current date tells the app whether today's rate update exists:

```ts
async checkForPriceUpdate() {
  const today = new Date().toISOString().split("T")[0];
  const res = await getDoc(doc(this.fs, "priceUpdate", today));
  return res.exists();
}
```

That avoids recalculating on every page load when rate has not changed. It also catches a day where the update has not run.

## Charts use the same structures

Charts are driven by the same metal and product structures, not a reporting copy. Each series reads the same purity and rate model the product uses. When an operator looks at a chart then opens a product, numbers agree because both paths use the same pricing structures.

Workers and pub/sub handle timing. The data model handles meaning. Once purity conversion, variant price rows, and incremental updates were consistent, live pricing stopped being a UI problem.

The tricky part is not the first calculation. It is the tenth update on the same day. If one screen recalculated on render, another read a cached row, and a third only updated the gold rate, the shop ends up with three prices for one necklace. PUB/SUB plus worker-written rows gives every screen one answer.

## What I would tell someone building this

Store purity as data, not display text. Do not scatter hardcoded 22K math in template files. A ratio matrix makes conversions testable and consistent.

Do not recalculate the whole catalog on every rate tick. Push the change and update only affected variants. Full recalculations are slow and make rounding differences between screens.

Keep one pricing formula. Do not let charts, product pages, and admin use separate math. They will disagree eventually, and nobody will know which number is right.

Use workers to write stable price rows. Do not rely on every browser tab doing the same calculation at render time. The server side should produce predictable pricing data.

Check the daily update document. Do not recalculate when the rate has not changed. Do not silently skip a day either. A date-keyed marker covers both.

Make price breakup visible. Do not hide the calculation inside a single final number. If a customer or admin asks why the price is what it is, the breakup is the answer.

Test a rate change with multiple product pages open. Do not only test on one screen. The hard bug is inconsistency between screens, not the formula itself.

The hard part was not displaying a number. It was making every component, chart, and product variant display the same number after a rate change.
