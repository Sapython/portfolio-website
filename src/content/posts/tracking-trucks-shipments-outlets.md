---
title: Tracking Trucks and Shipments Across Multiple Outlets
date: 2026-12-18
description: "A fleet and shipment system built around vehicle masters, outlet-level shipment tracking, number plate recognition, and timing data."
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

# Tracking Trucks and Shipments Across Multiple Outlets

A distribution business with multiple outlets needs to know which truck carries what, when it left, and which outlet received it. Sounds like a CRUD app until the trucks move between sites and one vehicle carries shipments for more than one outlet.

Ionic and Angular on Firebase, with a separate static web presence. Hardest part was managing trucks and shipments across outlets while tracking number plates and the shipments inside each truck.

## Master data and movement data

The app separates them.

Vehicle categories and vehicle records define what can be dispatched. Vendor records define who supplies or owns shipments. Outlets are locations that send and receive. Shipment records attach products and values to a vehicle and track status through the trip.

Mobile UI mirrors those objects in tabs for shipments, vehicles, and vendors. Each tab has its own service and summary components: day-wise summaries, bar graph tables, vouchers, expense accordions. Shared across billing and reporting screens instead of rewritten per page.

That kept questions simple. What is in this truck? Query the shipments attached to a vehicle. What did this outlet receive? Query shipments for the outlet. No mystery.

Why separate it? Master data changes slowly. Vehicle categories, vendors, and outlets should not be rewritten every time a shipment moves. Movement data changes constantly. Mixing them makes reports wrong and roles confusing.

## Plates and timing

Tracking vehicles in real operations needed more than an ID field. Staff could type plate numbers by hand, but manual entry gets inconsistent fast. We added number plate recognition and truck timing management.

Plate recognition gives the vehicle identity in a form shipment and vehicle records can match. Timing records when a truck is expected or seen at an outlet. Together they answer whether a vehicle reached its destination on time, or whether a shipment is still attached to an open run.

Timing data helps day-wise summaries too. A vehicle sitting too long at an outlet shows up instead of being buried in an open shipment.

What if two outlets see the same plate? The timing record has the outlet context. The vehicle record is shared, but the trip timing is per movement. That lets you look at a truck's day across outlets instead of only tracking whether it exists.

## Excel and vouchers

Field staff use spreadsheets. Shipments screen accepts Excel and CSV input, parses with `xlsx`, validates headers, rejects malformed files before they touch records. Voucher screen turns a shipment into a printable or exportable document operators can sign or hand over.

The Excel check is simple but needed. Header length must match row length. A bad sheet can create half-imported shipments if you write while parsing. Parse first, validate, then write.

Reports use the same data for day-wise summaries and bar graphs. No separate analytics database. Shipment and vehicle documents are the source for operational views.

Permissions and user management are in the app. Fleet operations involve drivers, outlet staff, accounting, admins. Each role sees a different subset of actions. Keeping permissions close to route and service layer stopped the UI offering actions users could not complete.

Labour, vehicle category, vendor master, account expense, user permission, and form settings each have their own service and screens. That looks like a lot of pieces, but it maps to how a fleet office actually works. One person manages vendors, another handles drivers and labour, accounting handles expenses.

## What I would tell someone building this

Separate master data from movement records. Do not mix vehicle categories, vendors, outlets with daily shipment state. Master data changes slowly. Movement changes constantly.

Do not rely on typed number plates. Use recognition where you can, and keep timing alongside the plate. A plate number alone tells you which truck. Timing tells you whether it should be there.

Validate imports before writing. Do not trust an Excel upload just because it has headers. Check header count and malformed rows. Field data is messy.

Make vouchers part of the shipment flow. Do not bolt printing on later. The voucher is the handover proof. Build it from the same shipment document.

Put permissions near the service. Do not hide actions only in the UI. If a role cannot do something, the write should be blocked server-side too.

Keep summaries derived from the same documents. Do not build a second model for dashboards. The shipment and vehicle records already hold what the day-wise summary needs.

Do not skip the outlet dimension. A truck is not useful as a single global record. The shipment and timing need outlet context or the reports cannot answer where something happened.

It was not about one clever algorithm. It was keeping master data stable while movement records changed constantly, and making plate identity and timing trustworthy enough that the reports meant something.
