# Eventify — front end

An event management and booking platform. Organizers create and publish events with ticket tiers and manage them from a dashboard. Attendees browse, pick tickets and check out.

This is the Next.js front end. The API lives in [be-event](https://github.com/imambahy/be-event). Built as a mini project at Purwadhika (Aug – Oct 2025).

![Home: event discovery with search and category filters](docs/screenshots/home.png)

| Event detail and ticket selection | Organizer dashboard |
| --- | --- |
| ![Event detail](docs/screenshots/event-detail.png) | ![Dashboard](docs/screenshots/dashboard.png) |

| Manage events | Mobile |
| --- | --- |
| ![Manage events](docs/screenshots/dashboard-events.png) | <img src="docs/screenshots/home-mobile.png" alt="Home on mobile" width="260" /> |

> The screenshots are from a local run with sample data. The hosted demo's API is offline.

## Features

- **Discovery.** Search events and filter them by category, with each event on its own page.
- **Tickets and checkout.** Pick ticket tiers and quantities, then check out with points, coupons or vouchers. Payment proof is uploaded for the organizer to confirm.
- **Accounts.** Register as a customer or an organizer, sign in with JWT, reset your password, and edit your profile. Customers can sign up with a referral code.
- **Organizer dashboard.**
  - Overview stats.
  - Create, edit, publish and delete events.
  - Ticket types, vouchers, transactions to confirm or reject, and the attendee list.
- **Customer area.** My tickets, transaction history and reviews.

## Tech stack

- **Framework:** Next.js 15 (App Router), React 19, TypeScript
- **Data:** TanStack Query, Axios, Zustand
- **Forms:** React Hook Form, Zod
- **UI:** Tailwind CSS 4, Radix UI (shadcn/ui), lucide-react, react-dropzone

## Run locally

Start the API first (see [be-event](https://github.com/imambahy/be-event)). In development it accepts requests from `http://localhost:3000` and `http://localhost:3001`.

```bash
npm install
echo "NEXT_PUBLIC_API_URL=http://localhost:8000" > .env.local
npm run dev
```

Open http://localhost:3000.

## Project structure

```
src/
  app/          routes: home, events/[slug], auth, dashboard/*, payment, my-tickets, profile
  components/   UI and feature components
  services/     API calls
  hooks/        TanStack Query hooks
  contexts/     auth context
  validations/  Zod schemas
  lib/          Axios instance (JWT header, 401 handling)
```
