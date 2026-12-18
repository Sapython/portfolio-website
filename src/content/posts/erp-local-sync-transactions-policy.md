---
title: "Local Sync, Transactions, and Policy in a Large Inventory ERP"
date: 2026-12-18
description: "Notes from building a large inventory and operations ERP: balanced master inventory transactions, a node-based flow engine, and treating policy as an engineering constraint."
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

# Local Sync, Transactions, and Policy in a Large Inventory ERP

The inventory and operations ERP grew into a lot of product. Inventory, purchasing, vendors, semi-processed items, recipes, HR and attendance, expenses, analytics, notifications, permissions, and a visual flow builder. Next.js and React on Firebase Firestore and Cloud Functions.

The hard parts were not any one screen. Local syncing, legal policies, and managing a large ERP so the numbers stayed trustworthy.

## Two truths that drift

Inventory exists in two places. What a location has on hand and what the master record says exists across locations. Those two numbers drift if each write updates only one side.

The balanced inventory sync does both in a Firestore transaction. It loads current stock at a location, reads master inventory records, then writes the updated location storage document and updated master totals in the same transaction. Each master item keeps a `locationQuantities` map, so the total can be rebuilt and checked. Duplicate storage docs are removed after the transaction.

```ts
await runTransaction(db, async (transaction) => {
  const masterSnapshots = await Promise.all(masterRefs.map((ref) => transaction.get(ref)));

  for (let i = 0; i < items.length; i += 1) {
    const nextQuantity = Number(items[i].actualQuantity || 0);
    const previousQuantity = Number(existingDocs[i]?.data().quantity || 0);
    const nextTotal = Math.max(0, previousTotal - previousQuantity + nextQuantity);

    transaction.set(storageDocRef, { quantity: nextQuantity }, { merge: true });
    transaction.set(masterRef, {
      totalQuantity: nextTotal,
      locationQuantities: nextLocationQuantities,
    }, { merge: true });
  }
});
```

The `previousQuantity` subtraction is important. If master total is 100 and the location currently has 30, setting the location to 40 should add 10, not set master to 40. The code does `previousTotal - previousQuantity + nextQuantity`. It also clamps at zero.

Duplicates were a real cleanup problem. Older data could have two storage docs for the same item. The sync groups existing storage docs by item ID, uses the first, and deletes extras after the transaction. Without that, the same location had two lines and totals depended on which one you read.

Local syncing affects reads too. When a screen edits a quantity locally, the write path goes through the same reconciliation function. Not an optimistic update that never reaches the master record. The database transaction is the only place the total changes.

## Flow builder

The ERP has a flow builder for condition routing, alerts, purchase workflows, expense syncing. Every automation as a page-specific script would make the codebase unmanageable.

The flow engine uses a node model. Each node has `setInput`, `getOutput`, `process`, a property component, and a visual component. `getOutput` triggers processing lazily, so a node runs only when the next node asks for data. Edges connect nodes into a graph. A node registry and factory create nodes from type and config.

Why lazy? Imagine a flow where a condition filters out all items. If nodes eagerly computed on connect, every downstream node would run on empty input or stale input. Lazy `getOutput` means processing happens when data is actually requested, and cascade order follows the graph.

Why node classes instead of one giant function? A condition node evaluates conditions and forwards or blocks items. A vendor node generates purchase data. Each node owns its config, its UI properties, and its visual. Adding a node type is adding a class and a factory. It is not a general workflow platform. Just enough structure to keep automations testable and visual.

## Policy is code

Legal and compliance policies are not a document attached at the end. They show up as constraints:

- Role-based permissions and permission checks on routes and services.
- Audit fields on records that change state.
- Access rules on Firestore collections and storage.
- Export and report paths for data that must leave the system.
- Clear boundaries around what each module can read and write.

Notifications and attendance have policy edges too. Who can see an employee record, who can approve leave, who gets a low-stock alert. Putting checks in the service layer made them harder to forget in a new screen.

There are Cloud Functions for scheduled checks: expiring ingredient batches, expiring semi-processed batches, low stock ingredients, email notifications. Those jobs also need permission to read the data and write the alert. Policy is not only UI access. It is background jobs and export paths too.

## Managing the size

A large ERP gets hard to manage when every feature invents its own data shape. It stays workable when types, service functions, and module boundaries are predictable. Lots of docs, many screens. The fix was good code with clear ownership, not a clever trick.

The repo has a docs folder with architecture migration, flow manager design, permissions, analytics stages, WAC, notifications, and service layer notes. That was not vanity documentation. In a project this size, future me needs to know why the inventory transaction subtracts previous quantity and how the flow engine evaluates nodes.

## What I would tell someone building this

If two records must stay equal, write them in one transaction. Do not update the location quantity and then update master totals in a separate call. The second call will fail eventually and you get drift.

Do not do optimistic writes on inventory totals. Update the UI after the transaction succeeds. On-hand stock is not a number to fake.

Clean duplicates during reconciliation. Do not assume one storage document per item per location. Old data and retries create duplicates.

Make flow nodes lazy and self-contained. Do not build one giant function that knows every automation. A node only runs when its output is requested, and each node owns its properties and visuals.

Put policy checks in the service layer. Do not rely on hiding buttons. Permissions, audit fields, and collection access rules need to hold even when someone calls the API directly.

Keep types and service functions predictable. Do not let each module invent its own database shape. In a large ERP, consistency saves more time than clever abstractions.

Write docs for the weird parts. Not for every component. For the flow engine, the inventory sync, the permission model.

The hard parts were where two truths had to stay equal. Location stock and master stock. UI state and server state. Automation rules and business rules. Transactions and explicit service functions solved those. The rest was discipline.
