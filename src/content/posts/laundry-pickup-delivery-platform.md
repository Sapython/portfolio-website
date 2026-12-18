---
title: A Laundry Pickup Platform with Customer, Delivery, and Admin Apps
date: 2026-12-18
description: "Architecture notes on a laundry booking platform: phone OTP auth, pickup scheduling, delivery tracking, and a shared Firebase backend."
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

# A Laundry Pickup Platform with Customer, Delivery, and Admin Apps

Three apps and a landing page. Customer app and delivery app are Ionic and Angular on Android with Capacitor. Admin is Angular desktop. Firebase gives auth, Firestore, Cloud Functions.

No single hard feature. Straightforward product work: bookings, pickup addresses, scheduling, status tracking, notifications across three clients. The job was keeping the booking lifecycle consistent everywhere.

## Customer flow

Customer app handles phone and OTP auth, email login, signup, password reset, terms acceptance. Booking flow: add pickup address, choose date and time, review service, confirm.

Then the app tracks the booking through status screens: upcoming, in progress, schedule set, booking details, cancel request. Profile, address management, invite flow, notification centre, contact, rating. App accepts images through a drop-zone directive for pickup instructions or garment photos.

Google Maps handles address and location. Capacitor geolocation gives the native Android build the current position.

The pickup flow has a few states that matter. Pickup address is not the same as delivery address. Schedule is not the same as booking confirmation. The app has separate screens for choose pickup address, date-time, bookings, booking status, booking details, in-progress, and cancel request. Splitting those screens made the state transitions explicit.

## Delivery and admin

Delivery app handles pickup and delivery stages. Same Angular and Ionic patterns, same Firebase project. Drivers see assigned bookings, update status, manage route. Admin panel is operations view: users, bookings, services, payments, reports, charts.

The delivery app shows booking cards, delivery details, notifications, registration, and a profile area. It uses the same booking documents as the customer app. Status changes by the driver show up on the customer side without a separate sync endpoint.

Cloud Functions handle server-side user operations. Create app users with system-generated IDs. Check if a phone number is registered. Handle auth operations that should not run directly from the client.

The user creation function uses a counter document to generate sequential user IDs like `A-1`, `A-2`, and increments the letter after 999. That is a custom ID scheme, but it runs on the server, so the client does not race to pick the next ID.

## One booking document

The booking document is the shared source of truth. Customer app, delivery app, admin all read and write the same lifecycle. Status changes go on the booking. Customer sees the same state the delivery agent sees.

That is the main thing about this project. Multi-app service businesses get messy when each client invents its own status model or duplicates booking data. Here apps stayed thin and the booking document carried the state.

The admin desktop app has its own auth guard and login guard. It reads bookings, users, services, and reports from Firestore and shows charts. It does not reinvent the booking model. It is another view on the same documents.

## What I would tell someone building this

Make the booking document the source of truth. Do not create separate copies for customer, driver, and admin. They will disagree.

Keep status transitions in one place. Do not let each app invent its own status names. Upcoming, in progress, schedule set, cancel requested should mean the same thing everywhere.

Do server-side account operations in Cloud Functions. Do not create auth users directly from the mobile client. System-generated IDs and duplicate phone checks belong on the server.

Keep the landing page separate and static. Do not bundle marketing pages into the product apps. It only needs to load fast and link to the apps.

Share the Firebase project across the product apps. Do not spin up a second backend for the delivery app. They operate on the same bookings.

Keep operations views simple. Do not build a separate reporting database if the booking documents already contain what admin needs.

Test the cross-app status flow. Create a booking in the customer app, move it in the delivery app, and check the admin and customer views. Do not test each app in isolation only.

The landing page is separate and static. Product apps share the Firebase backend. Admin gives operations the view to manage the flow.
