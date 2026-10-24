# Ceremonio (Showcase)

A premium, mobile-first, an event-planning PWA.
Clients design digital invitations, manage guests & RSVPs, plan the reception floor
plan, track finances, and build playlists — all from their phone.

Live at **[ceremonio.vercel.app](https://ceremonio.vercel.app)**.

> This is a showcase/overview repo. Ceremonio is a group product meant for real market, so its full source stays private. This page describes what
> the app does and how it's built.
<img width="1718" height="983" alt="Screenshot_12" src="https://github.com/user-attachments/assets/597efac5-82eb-4638-a918-cb81f384b6aa" />

![screenshot placeholder](https://placehold.co/900x500?text=Screenshots+coming+soon)

## Features

- **Digital invitations** — customizable invitation designs; what the client designs
  in the app is exactly what guests see on the public RSVP page
- **Guests & RSVPs** — manage guests by side/group/type/diet, track RSVP status
- **Seating / floor plan** — plan the reception floor layout
- **Finances** — budget tracking
- **Playlist** — collect song requests for the reception
- **Multi-event support** — weddings, engagements, anniversaries, baptisms
- **Partner accounts** — two partners can share and co-edit the same event via a PIN
- **Offline-first** — works fully offline/locally with no account; optionally syncs
  in real time across devices when signed in
- **PWA + Play Store** — installable as a Progressive Web App, also shipped to the
  Play Store as a wrapped app

## Tech stack

- **Framework:** Next.js (App Router), React, TypeScript
- **Styling:** Tailwind CSS, Framer Motion
- **Backend:** Supabase (Postgres, Auth, Realtime)
- **Hosting:** Vercel

## Setup

This repo is documentation-only (no source — see [why](#why-no-source)), so there's
nothing to install or run here. To try the product itself, visit
[ceremonio.vercel.app](https://ceremonio.vercel.app) — no install needed, or "Add to
Home Screen" on mobile to install it as a PWA.

## Architectural decisions

- **Offline-first, sync-optional.** The working copy of an event's data lives in
  session storage; Supabase sync is an enhancement, not a requirement. This means the
  app is instantly usable with zero signup friction, and never depends on network
  availability for core editing.
- **Supabase over a custom backend.** Postgres + Auth + Realtime out of the box meant
  less infrastructure to own, while `SECURITY DEFINER` Postgres functions (e.g. the
  partner-PIN flow) keep sensitive operations enforced at the database layer, not just
  in app code.
- **One shared invitation renderer.** The same component renders the client's live
  editor preview and the public guest-facing page, so the two can never visually drift
  apart.
- **PWA first, native app second.** Shipping as a PWA meant one codebase for web and
  "installed app" on every platform; the Play Store version wraps the same deployed
  site (TWA) rather than forking a separate native codebase.

## Folder structure

Source is private; at a high level the app is organized as a standard Next.js App
Router project — route groups per feature area (dashboard, guests, seating,
invitation, finances, playlist), shared UI components, and a `lib/` layer for the
data model, i18n, and Supabase access.

## Why no source

Ceremonio is a group product with other contributors, so the running codebase
stays private. This repo exists so the project is still visible on my profile — see
[My role](#my-role) below, and the [Flask prototype](#origin) for real, runnable
source from this project's origin.

## Future improvements

- Custom domain (moving off `*.vercel.app` so the Play Store app isn't tied to a
  Vercel-owned URL)
- More granular guest-side analytics
- Expanding language support beyond Greek/English/German

## Origin

Ceremonio started as a solo Flask prototype to validate the idea end-to-end —
see **[ceremonio-demo-flask-app](https://github.com/Blizzard02/ceremonio-demo-flask-app)**
for that original version, which is fully public. As the project grew into a larger
effort with a team and a real product direction, it was rebuilt as the Next.js app
described above.

## My role

Contributor on the current product; sole author of the original Flask prototype.
