---
title: A Salon Booking Suite with Loyalty, Payments, and Three Clients
date: 2026-12-18
description: "How a salon platform connected an Expo React Native customer app, Angular admin tools, Firebase, and Razorpay around appointments and loyalty."
author: Kumar Saptam
tags:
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

# A Salon Booking Suite with Loyalty, Payments, and Three Clients

The salon platform grew into a set of apps around one business. Customer mobile app, salon admin panel, web client. Customer app is React Native and Expo. Admin tools use Angular, Angular Material, and Firebase.

No single hard technical problem here. The work was wiring appointments, stylists, services, payments, and loyalty into one consistent flow across clients.

## Customer app

Expo app handles the booking journey. Services, popular stylists, packages, offers. Customer picks a service, stylist, time, address, pays, tracks appointments.

Screens cover the stuff around that too. Login, signup, profile, notifications, reviews and ratings, loyalty points, coupons, invite friends, settings. React Navigation for the stack, Expo modules for fonts and UI, Firebase for data. Razorpay for payments.

Loyalty is a small product inside the app. Points have a balance view, expiry view, coupon cards, redemption flow. There are components for total points, expiring coins, loyalty coupon cards, redeem buttons, and redeem coupon cards. Kept loyalty visible as its own concept instead of hiding it in an offers screen.

Why separate loyalty components? Because loyalty has its own states. Earning points, expiring points, redeeming a coupon, expiring a coupon. If that lives inside a generic offers list, the UI becomes a set of conditionals. Separate cards and screens made the flow easier to reason about.

The booking flow uses React Navigation screens for home, menu, services, popular stylist, schedule, location/address, payment, confirmation, and appointment history. The app uses Firebase for backend reads and Razorpay for payment. Maps and places autocomplete handle addresses.

## Admin and web

Angular admin is operations. Services, bookings, staff, customers. Charts and PDF exports for reporting. Angular Material, Chart.js, Firebase.

The other Angular client and React web app cover public and management-facing parts of the same domain. All read from the same Firebase collections. Add a service in admin and it appears in the customer app without a sync job.

Admin has authentication with login, signup, OTP verification, and forgot password. The admin panel has dashboard, reports, charts, and service management. Because the admin and mobile app share Firestore collections, a new service or stylist is available in both without a separate publish step.

## Shared domain

The important choice was keeping the domain model consistent across clients. Service has name, category, duration, price. Stylist has schedule and services. Booking connects customer, stylist, service, time slot, payment. Loyalty points connect to a customer and an order.

Once those links are explicit in Firestore, apps stay thin. Mobile app focuses on booking. Admin focuses on operations. Web client focuses on presentation. None needs its own copy of catalog or loyalty rules.

The payments link matters for reporting. A payment is not a standalone transaction. It belongs to a booking. That lets admin reports group revenue by service, stylist, or period without reconciling two collections by hand.

## What I would tell someone building this

Make the links explicit in the data model. Do not store a booking as a bag of names and prices. Link customer, stylist, service, slot, payment. Then every client reads the same relationships.

Keep apps thin. Do not put loyalty calculations in the mobile app and copy them in admin. Put rules in shared backend functions or one service.

Keep loyalty separate. Do not bury points inside an offers list. It has balances, expiry, redemption. Give it its own screens and data shapes.

Attach payments to the booking. Do not keep payment records floating separately. Refunds, reports, and customer history need the booking link.

Use one Firebase project per product. Do not make each client own its own copy of the catalogue. The sync problem disappears if there is nothing to sync.

Do not over-engineer the infrastructure. This product did not need a custom backend. Firestore plus Razorpay plus thin clients was enough.

There is no novel infrastructure here. The value was getting the product flows and data model right across multiple apps, and keeping loyalty and payments attached to the booking instead of bolting them on later.
