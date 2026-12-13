# Rashedy — Restaurant Ordering System

A two-sided ordering system built for a restaurant client in Egypt. Customers order from a Flutter app; the restaurant runs the whole operation from a separate Flutter dashboard.

The customer app is published here as a signed Android release: [v1.0.0](https://github.com/AhmedOmara-Flutter/rashedy/releases/tag/v1.0.0) (`app-release.apk`, 49 MB).

## The two sides

**Customer app** — [elrasheedy-resturant](https://github.com/AhmedOmara-Flutter/elrasheedy-resturant)

- Menu by category, product details, search and filters
- Offers: flash offers, bundle offers and coupons
- Cart, checkout, and delivery address selection on a map
- Order review and order tracking
- Favorites, reviews and ratings
- Restaurant open/closed status
- Push notifications
- Arabic and English

**Restaurant dashboard** — [elrasheedy-dashboard](https://github.com/AhmedOmara-Flutter/elrasheedy-dashboard)

- Orders: incoming orders, order details, order review, cart status
- Products: add, edit, categories, my products
- Coupons, offers, flash offers and bundle offers
- Clients list and customer statistics
- Push notifications to all customers or to a single customer
- Inventory, best sellers, daily reports and statistics
- Reviews, settings and admin

## Built with

Flutter and Dart, BLoC/Cubit for state management, get_it for dependency injection, Firebase (Authentication, Cloud Firestore, Cloud Messaging, Remote Config, Crashlytics, Analytics) and Supabase. The dashboard is built with responsive desktop and mobile layouts.

## Install the app

1. Open the [v1.0.0 release](https://github.com/AhmedOmara-Flutter/rashedy/releases/tag/v1.0.0).
2. Download `app-release.apk` from the Assets section.
3. Install it on an Android phone. If the phone blocks the install, allow installing from unknown sources and try again.

## Source code

This repository holds the release build. The source is in two repositories:

- [elrasheedy-resturant](https://github.com/AhmedOmara-Flutter/elrasheedy-resturant) — the customer app.
- [elrasheedy-dashboard](https://github.com/AhmedOmara-Flutter/elrasheedy-dashboard) — the restaurant dashboard.
