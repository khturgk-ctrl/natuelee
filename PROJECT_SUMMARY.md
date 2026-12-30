# Naturlee Wellness – project summary

Bilingual (Hebrew / English) mobile and web app for naturopathy, nutrition and herbal products. Built on Lovable, with a Supabase backend (project `natuelee`). Status: not published yet.

## What is built
- Expo (React Native) app with tab screens: home, library, sessions, shop.
- Additional screens: account, shop assistant, booking, cart, product page, sample plan, settings, thank-you.
- Shop reads the live product list (about 40 products in 8 categories) from natur-lee.com through a server function, so names and prices follow the website.
- Booking: Sunday–Thursday sessions from 09:00 (last start 18:00), Friday 09:00–15:00, closed on Shabbat.
- No in-app payment. Orders and bookings are confirmed over WhatsApp, and payment details are sent afterwards.
- Content is written as general, cosmetic and nutritional-preventive information, with no medical claims.

## Backend (Supabase)
Five tables, all with row-level security: `user_roles`, `customers`, `orders`, `order_items`, `appointments`. Each customer can see only their own rows.
Helper functions: `get_taken_slots` (booked time slots) and `has_role` (role check).

## Open items
- Register the first admin account in the app, then grant it the admin role.
- Fix the shop loading in the browser preview.
- Decide prices for any product that is not on the website.
- Connect the Lovable project to this repository so the full source (code and images) is synced here.

## Status update (30.12.2026)
- Website natur-lee.com: DNS was pointed at Lovable on 28-29.12 and caused a "Project not found" error. The records were restored to WordPress.com and the site (root, www, sitemap) answers normally.
- Social: the 37 scheduled product posts (18:00, 30.12 to 25.2) now publish to Instagram and LinkedIn. LinkedIn is a personal profile connected through Metricool. The 11:30 educational posts are being extended to LinkedIn in batches.
- Security: the Supabase secret key is being rotated (new key first, then the old one is deleted). Keys are never stored here.

_No keys, secrets or customer data are stored in this repository._
