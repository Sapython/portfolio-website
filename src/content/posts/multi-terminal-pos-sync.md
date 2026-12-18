---
title: Multi-Terminal POS Sync on a Local Network
date: 2026-12-18
description: "Why offline billing breaks when several terminals share one shop, and how a local server, mDNS discovery, master/slave roles, and dual writes kept data consistent."
author: Kumar Saptam
tags:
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

# Multi-Terminal POS Sync on a Local Network

A shop rarely runs one billing terminal. Counter machine, waiter station, maybe a tablet near the kitchen. All of them create bills, fire KOTs, print receipts, and settle payments. The internet can drop at any moment.

Making those terminals work offline, work across operating systems, and stay in sync was the hardest part of the point-of-sale system.

## The setup

The POS client is Angular wrapped in Electron. Billing, tables, KOTs, split bills, settlement, reports, ESC/POS printing. A Go backend handles business data, catalog, counters, billing lifecycle, audit log, reports, and archive exports. PostgreSQL, migrations, transactional counters for bill numbers and tokens.

That backend is the long-term source of truth. It is not always reachable from the shop floor. So the terminal cannot be a thin client. Simple as that.

The backend migration had a few deliberate choices. Firestore document IDs stayed as text primary keys so migrated IDs did not change. Active operational state moved to relational tables. Historic bills, KOTs, printable bills, and migration source records kept JSONB snapshots. Business counters use transactional SQL instead of Firestore increment. There is an audit log, an integration outbox, and report exports and archive jobs.

Those details matter for sync because the local server and the terminal are not the only writers forever. The Go backend has to own counter allocation and audit rows when it is reachable, and the local layer has to survive when it is not.

## Local server and mDNS

Each shop runs a local server on its own network. The server advertises with mDNS, and the other terminals discover it without anyone typing an IP.

Why mDNS? What if the shop changes routers, uses a mobile hotspot, or sits behind a double NAT? mDNS discovery on the local link means terminals find each other on whatever network they are attached to.

One terminal is master. Other terminals connect as slaves for shared operational state. The master is the tie-breaker. When two terminals try to mutate the same table, token, or bill, the master decides the order.

Master/slave is not here to make the architecture sound distributed. It removes ambiguity. Offline systems fail when two nodes both think they own the latest value and nobody says who wins.

A simpler design would be one local server that every terminal writes to. We still needed roles because the local server itself can run on a machine that is also a billing terminal, and one node has to serialize competing writes. The master role answers that. The other terminals do not guess conflict order.

## Dual writes as a lock

Writes were the hard consistency problem. A settlement touches the bill, payments, counters, table state, KOT status, and reporting data. If a terminal writes locally and the local server writes somewhere else, they drift.

We used dual writes as part of the locking mechanism. A write lands in local state and the shared store under the same operation lock. The master serializes the operation and keeps both copies aligned. If the operation fails halfway, the lock prevents another terminal from reading or writing that entity until it is reconciled.

Same idea in the backend. Counters allocate in one transaction:

```sql
update business_counters
set next_value = next_value + 1,
    last_allocated_at = now()
where business_id = $1
  and counter_key = $2
returning next_value - 1 as allocated_value;
```

Two terminals cannot get the same bill number if allocation happens inside one transaction. On the client, the local cache keeps menu and operational state available when the network is gone. IndexedDB holds the menu shape the Angular app already expected, so moving reads to the Go backend did not break offline.

The operation lock is not a database lock across machines. It is a logical lock on the entity being changed inside the master's write flow. That is enough because the master is the only one serializing shared writes. If you allow every terminal to write the shared store directly, dual writes become optimistic and the lock stops meaning anything.

## Different machines, same app

System compatibility was the other half. Electron gave one app across Windows, macOS, and Linux. Printing still depended on the machine. Receipt printers speak ESC/POS, and Bluetooth and USB transports differ by driver and OS. The printing layer encodes commands separately from the transport, so billing does not care whether a receipt goes to USB or Bluetooth.

Electron brought its own failure modes too. Restarts during a bill, stale renderer caches, updates that behave differently on different machines. The POS keeps enough local state to survive a restart without losing an in-progress bill. The audit log records financial operations that matter.

Reports and archives also had to work offline. Local report views read from the client cache while the backend owns bundle generation and archive exports. Old bills move into archive bundles instead of staying in the hot operational path.

## What I would tell someone building this

Pick one owner for writes. Do not let two terminals both believe they are authoritative. Master/slave sounds old-school, but it gives you a clear conflict rule without dragging in consensus protocols.

Lock the operation, not just the row. Dual writes only help if the local state and shared store change under the same lock. Otherwise a crash in the middle leaves two truths.

Allocate numbers in a transaction. Do not use an increment on a cached value. Bill numbers and tokens are where duplicate data becomes visible to customers immediately.

Keep the menu and operational state locally. Do not make a thin client for a shop network. The internet is the thing that fails. The local server is what keeps billing alive.

Test a restart mid-bill. Kill the app during settlement and reopen it. If the bill disappears or duplicates, your local state is not durable enough.

Test two terminals on the same table at the same time. Do not assume it works because one terminal did. The master has to serialize them and both terminals should end up with the same final state.

Keep printing separate from billing. Printers fail more often than billing logic. Encode the receipt once, retry the bytes, and let the operator reprint.

Offline-first POS does not need a distributed consensus algorithm. It needs clear ownership and boring rules. Local network first. One master. Dual writes under a lock. Transactional counters. Local menu cache. Printing behind a driver.
