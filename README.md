# SemaKazi

> A skills, reputation and discovery platform for Kenya's informal economy, starting with fundis (skilled tradespeople).

## Problem

Most of Kenya's workforce is in the informal sector. Many skilled fundis,
such as electricians, plumbers, carpenters, mechanics, welders and tailors,
rely on word of mouth and have no simple way to show their work to someone new.

- Skilled workers are overlooked because they are less connected
- Clients have little consistent information for comparing workers
- Photos, reviews and recommendations are scattered across chats and social media

## What SemaKazi does

Workers get a public profile with three trust signals: **proof of work**
(examples of completed jobs), **client reviews** and **peer endorsements**.
Clients use them to make a more informed choice before making contact.

These signals are information, not guarantees. SemaKazi does not certify
workers or verify their identity or skills.

SemaKazi is a directory and reputation platform, not a booking or payment
marketplace. Clients and workers agree prices, dates and payment directly.

## Who it's for

- **Workers** who want to show their skills and reach clients beyond their
  existing network
- **Clients** who want to see someone's work and reputation before
  contacting them

## What works today

- Registration and login as a fundi or a client
- Fundi profiles with trade, location, bio and phone number
- Proof of work, added as an image link with a caption
- Client ratings and reviews, and skill endorsements
- Search by trade and location, without an account
- Contact by phone, WhatsApp or a simple job request

## Planned for v1

- One account for both roles, with an optional professional profile
- Account recovery
- A fixed list of launch trades that can be extended without code changes
- Photo upload from a phone
- Stronger review and endorsement rules
- Reporting, basic moderation and contact privacy

## Not in v1

- Payments or escrow
- Real-time chat
- Bidding or tenders
- Booking calendars (a job request is only a way to make contact)
- Automated guarantees of quality
- SMS/USSD access

See the [PRD](docs/PRD.md) for full scope, decisions and pilot measures.

## Tech stack

| Layer | Choice |
|---|---|
| Backend | Node.js + Express |
| Database | SQLite (better-sqlite3) |
| Auth | JWT + bcrypt |
| Frontend | HTML/CSS/JS |
| Media | External image links for now; upload is planned |
| Deployment | Render; see the [deployment guide](docs/DEPLOY_RENDER.md) |

## Project status

The first version is built. It is now being improved for a small pilot.

| Phase | Scope | Status |
|---|---|---|
| 0 | [Backend](docs/BACKEND_AUDIT.md) and [frontend](docs/FRONTEND_AUDIT.md) audits | ✅ |
| 1 | Product definition: PRD, trust and safety rules | ⏳ |
| 2 | UX and visual redesign | ⏳ |
| 3 | Core improvements: accounts, categories, uploads, trust, moderation | Planned |
| 4 | Deployment readiness | Planned |
| 5 | Small pilot in one area | Planned |
| 6 | Expansion, if the pilot supports it | Planned |

## Repo structure

```
semakazi/
├── docs/
│   ├── PRD.md
│   ├── BACKEND_AUDIT.md
│   ├── FRONTEND_AUDIT.md
│   ├── DATABASE_BACKUPS.md
│   └── DEPLOY_RENDER.md
├── semakazi-backend/       # See its own README for setup
│   └── src/
│       ├── db/
│       ├── middleware/
│       └── routes/
└── semakazi-frontend/
    ├── css/
    ├── js/
    │   ├── config.js
    │   ├── api.js
    │   └── nav.js
    └── pages/
        ├── register.html
        ├── login.html
        ├── search.html
        ├── profile.html
        └── dashboard.html
```

## Local setup

See `semakazi-backend/README.md` for backend setup instructions.

Once the backend is running (`npm run dev` on port 4000), serve the frontend
with any static file server, e.g.:

```bash
cd semakazi-frontend
python3 -m http.server 8080
```

Then visit `http://localhost:8080` in your browser.

Tested end-to-end locally: registration, login, fundi search,
profile view with reviews, and the dashboard flow (edit profile, add
proof-of-work).
