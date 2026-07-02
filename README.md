# Ceremonio (Showcase)

A premium, mobile-first, an event-planning PWA.
Clients design digital invitations, manage guests & RSVPs, plan the reception floor
plan, track finances, and build playlists — all from their phone.

Live at **[ceremonio.vercel.app](https://ceremonio.vercel.app)**.

> This is a showcase/overview repo. Ceremonio is a group product meant for real market, so its full source stays private. This page describes what
> the app does and how it's built.

## Features

- **Digital invitations** — customizable invitation designs; what the couple designs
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

## Origin

Ceremonio started as a solo Flask prototype to validate the idea end-to-end —
see **[ceremonio-demo-flask-app](https://github.com/Blizzard02/ceremonio-demo-flask-app)**
for that original version, which is fully public. As the project grew into a larger
effort with a team and a real product direction, it was rebuilt as the Next.js app
described above.

## My role

Contributor on the current product; sole author of the original Flask prototype.
