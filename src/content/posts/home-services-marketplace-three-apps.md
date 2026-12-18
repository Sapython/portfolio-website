---
title: Three Apps, One Backend for a Home Services Marketplace
date: 2026-12-18
description: "A short architecture note on a home services booking platform: customer, agent, and admin apps sharing a service catalogue, bookings, and notifications."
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

# Three Apps, One Backend for a Home Services Marketplace

A home services booking platform with three clients: customer app, agent app, admin panel. Customer and agent apps use Ionic, Angular, Capacitor. Admin is Angular. Firebase handles auth, Firestore, Cloud Messaging, and Cloud Functions.

No single dramatic algorithm here. Most of the work was coordination. Three apps, one service catalogue, one booking lifecycle, agent schedules that change every day.

## One catalogue, different views

The service catalogue is nested. Catalogue has categories. Categories have subcategories. Subcategories have services. Admin manages that tree. Both apps read it, but show different parts.

A Cloud Function duplicates a whole catalogue by walking categories, subcategories, and services and copying each document into a new tree. Why server-side? Easier to keep correct than asking admin UI to copy one level at a time. Customer app uses the same catalogue to render categories, service lists, and service details.

The duplicate function creates a new catalogue root, then copies each category, its subcategories, and its services. The parent IDs change at every level, so it has to write the new parent before using its generated ID in the child path. That is the kind of recursive copy that is easy to get wrong in a client screen. On the server it is one function with one path pattern.

Customer app keeps cart and address state in NgRx. Address creation, service selection, booking confirmation are multi-step flows. NgRx made state transitions explicit instead of hiding them in component fields. The new-address feature has actions, reducers, effects for cities, states, areas, and edit address. That is more code than local component state, but the flow survives navigation between pages.

Google Places calls go through Cloud Functions for address search, place details, and reverse geocoding. Maps API key stays on the server. Do not ship it in the client bundle.

## Agent schedules and status

Agent side runs on slots and working status. Each agent has daily slot docs. Scheduled Cloud Function at 01:00 IST updates whether the agent is working for the upcoming week. Another scheduled function cleans expired bookings.

Why compute working status from slots? An agent might have slots for the week, but if none are marked working, the agent should not show as available. The job reads the next seven days of slot docs and sets `working` based on whether any slot is working. It only writes when the current value is not a timestamp, so a manual status update is not overwritten.

Notifications use Firebase Cloud Messaging. When a notification document is created for an agent, a Firestore trigger sends the push to the stored notification token and records whether the send succeeded. Customers and agents see booking status updates through booking documents.

The notification trigger writes `sent`, `at`, and an error if token or content is missing. That makes notification failures visible in the document instead of disappearing in function logs.

Admin sits above both. Manages catalog, agents, bookings, coupons, taxes, payment settings. Handles PDF exports and operational views. The admin panel has the biggest surface: services, bookings, customers, agents, offers, reports.

## What broke when clients owned logic

The problems showed up when one client knew too much.

Places search with the API key in the customer app would expose a billable key. Moving it to a Cloud Function kept the key server side. The function has a CORS header and takes a search query or place ID, then returns the Google response.

Catalogue copy in the admin UI meant multiple requests, partial trees, and retries if one step failed. The Cloud Function moved that to one call that owns the tree walk.

Agent working status in the client meant it only updated when someone opened the app. A scheduled function runs regardless of whether anyone is online.

## What I would tell someone building this

Keep the catalogue in one place. Do not copy the service tree into each app. Duplicate catalogues go out of sync the first time admin renames a category.

Copy nested data on the server. Do not make the admin UI walk category, subcategory, and service levels one click at a time. A Cloud Function can copy the tree with consistent IDs.

Keep API keys on the server. Do not put Maps keys in the mobile app. Proxy place search through a function.

Let scheduled functions own time-based state. Do not make the client reset working status or expire bookings. The client is not running at 1 AM. The scheduler is.

Use triggers for notifications. Do not make every write path remember to send a push. A Firestore trigger on the notification doc keeps sending in one place.

Keep each client thin. Do not give the customer app admin logic or the admin panel customer UI. Each app reads shared collections and shows its role.

Use NgRx only where the flow spans screens. Do not put every button click in a store. Address and booking flows benefited. A simple page-local form did not.

The useful parts were boring. Nested catalogue copies that preserve the tree. Scheduled functions resetting state on a fixed clock. Server-side Maps calls. Booking statuses both sides read from one place.
