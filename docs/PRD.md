# PRD: SemaKazi

**Updated:** 2026-12-30
**Status:** Phase 1 product definition, for the first pilot
**Based on:** SemaKazi Project Capsule & Revamp Blueprint, [backend audit](BACKEND_AUDIT.md), [frontend audit](FRONTEND_AUDIT.md)

This document describes the product we are building towards. Parts of it are not built yet; [Current state](#current-state) lists the gaps.

## Summary

SemaKazi is a **skills, reputation and discovery platform** for Kenya's informal economy. Workers get a public profile that shows what they do, examples of their work, and what clients and other workers say about them. Clients use it to find and assess people they do not already know.

We start with fundis (skilled tradespeople). Other informal-sector work comes later, and only if a pilot shows that the model works.

> **North star:** make practical skills visible, reputations portable and good workers easier to discover.

## Problem

**Workers** depend on word of mouth and a small circle of repeat customers. They have no simple way to show past work to a stranger, and their reputation does not follow them to a new neighbourhood or customer. Skilled people are overlooked because they are less connected.

**Clients** ask around, rely on incomplete recommendations or take a chance. Photos, reviews and endorsements are scattered across chats and social media, if they exist at all, so workers are hard to compare.

## Positioning

SemaKazi is a **directory and reputation platform, not a booking or payment marketplace**. It helps people find and assess each other. Agreeing a price, doing the work and paying for it happen directly between the client and the worker.

| Audience | Message |
| --- | --- |
| Workers | Show your work. Build your name. Get discovered. |
| Clients | Find skilled people. See their work. Make a more informed choice. |

- **The name stays SemaKazi.**
- **"LinkedIn for jua kali"** explains the ambition, but is not a design guide. The product must be mobile-first, visual, location-aware and simple.
- **We do not promise quality.** SemaKazi improves the information a client has before making contact. It must not describe workers as guaranteed, certified or "verified" beyond what has actually been checked.

## Product decisions

These answer the questions raised while revising this PRD. Each one holds for v1 unless the evidence in the last column appears.

| ID | Question | Decision | Why | Revisit if |
| --- | --- | --- | --- | --- |
| D1 | Do job requests belong in v1? | **Yes, as a contact method only.** Call them "contact requests" in the app, and replace "Accepted" with wording such as "Happy to talk". | They are already built, help clients who prefer not to call, and give the pilot a contact signal we can count. | Users treat them as confirmed bookings, or hardly use them. |
| D2 | Are construction trades a launch category? | **No. Launch with the six listed trades.** Construction trades, such as masons, painters and tilers, are first in line afterwards. | "Construction" covers many different trades. A short list makes it easier to recruit enough workers in each one for searches to be useful. | The pilot shows clear demand, using the [expansion rules](#expansion-model). |
| D3 | Does the pilot need identity verification? | **No. It is not offered or shown in v1.** The team recruits pilot workers directly and handles impersonation through reports. | It does not prove skill, may give false confidence, and means collecting sensitive documents that must be protected. | Impersonation is confirmed during the pilot, or clients say its absence stops them making contact. Get data protection advice first. |
| D4 | What counts as a complete profile, an active profile and a meaningful work example? | **Use the [pilot definitions](#pilot-definitions) below**, and keep them unchanged during the pilot. | Changing a definition midway would make the results impossible to compare. | The pilot has ended. Record any change before the next one. |

## Users

| User | Needs | What SemaKazi gives them |
| --- | --- | --- |
| Worker | Visibility, credibility and customers | A shareable profile with service, location, work gallery, reviews and endorsements |
| Client | To find and assess a suitable worker | Search by service and location, profiles to compare, and a way to make contact |
| Administrator | To keep the directory useful and safe | Reports to review, and basic action on content and accounts |

## Account model

**One person has one account.** The same person may be a worker and a client, so nobody should need two accounts.

- Everyone who registers gets a **personal account**. It can contact workers, leave reviews and report content.
- Any account can optionally activate **one professional profile**, at sign-up or later. Activating it adds the worker features and removes nothing.
- Only accounts with an active professional profile appear in search, show a work gallery, or receive reviews and endorsements.
- People cannot review, endorse or send a request to themselves.
- **Browsing needs no account.** Anyone can search, open profiles and use the contact details a worker has chosen to show publicly.
- Administrator access is separate, and is never something a user can choose.

## Service categories

### Launch categories

1. Electricians
2. Plumbers
3. Carpenters
4. Mechanics
5. Welders
6. Tailors

The Project Capsule also mentions construction-related trades and other crafts. These are the first candidates to add after launch (D2).

### Expansion model

- **Categories are data, not code.** Adding one must not need a code change. Sign-up, profile editing and search all use the same list.
- **Categories have alternative names**, including Swahili ones, so a search for "fundi wa umeme" finds electricians.
- **All categories share the same profile and search.** We do not build special workflows for one category until users show they need them.

Possible later categories:

- Barbers, hairdressers and beauty professionals
- Caterers, cooks and event services
- Cleaners, repair technicians and domestic services
- Other independent service providers and micro-enterprises

A new category is added only when:

1. The pilot has been reviewed and the core model works for fundis.
2. Interviews and pilot data show demand from both workers and clients.
3. The existing profile, trust signals and moderation can serve it well.
4. A go/no-go decision is written down (#64).

## User journeys

### Worker

1. Create an account and activate a professional profile.
2. Add a name or business name, service, location, short bio and contact preference.
3. Upload photos of completed work with captions and, where possible, a date or context.
4. Share the profile link on WhatsApp or social media.
5. Appear in searches and receive enquiries.
6. Receive reviews from clients and endorsements from other workers.

### Client

1. Search by service and location, without registering.
2. Open profiles and look at work, reviews and endorsements, with a clear explanation of what each one means.
3. Contact the worker.
4. After a real interaction, optionally leave an honest review.

### Administrator

1. See reported profiles, reviews and photos.
2. Review the evidence, then keep, hide or remove the content.
3. Handle disputes and requests to correct information.

## Trust signals

Each signal is shown separately, with its limits explained. None may be presented as proof of something it cannot establish.

| Signal | What it tells a client | What it does not prove |
| --- | --- | --- |
| Proof of work | The worker has shown examples of relevant work | That they did the work, or how good it was |
| Client reviews | What reviewers say about their experience | That the review is fair, typical or genuine |
| Peer endorsements | Other workers recognise a stated skill | That the worker holds a licence or formal qualification |
| Identity verification | Some identity details were checked | Skill or quality |

**Identity verification is not a v1 feature.** It is defined here so that nothing else is mistaken for it. See D3 in [Product decisions](#product-decisions).

Issue #55 will define the exact wording, review rules, contact privacy and moderation process.

## MVP scope

### Included in v1

| Area | Requirement |
| --- | --- |
| Accounts | Registration, login, secure password storage and account recovery, using the one-account model |
| Professional profile | Create and edit name or business name, service, location, bio and contact preference |
| Work gallery | Upload photos from a phone, with captions and an optional date or context |
| Reviews | Ratings and comments with basic abuse controls, a clear indication of where a review came from, and a way for workers to respond or dispute |
| Endorsements | Skill endorsements from other workers, with a clear definition |
| Discovery | Search and simple filters by service and location, without an account |
| Public profile | A shareable link that opens well from WhatsApp on a phone |
| Contact | One clear way to contact a worker, respecting their preference |
| Safety | Reporting of profiles, reviews and photos, with a moderation process the team can actually run |
| Access | Mobile-first pages that work on small screens, older phones and limited data |

### Excluded from v1

| Excluded | What happens instead |
| --- | --- |
| Payments | Client and worker pay each other directly |
| Escrow or holding customer funds | None. SemaKazi never handles money |
| Real-time chat | Phone, WhatsApp or a simple contact request |
| Bidding, tenders or auctions | Clients choose whom to contact |
| Booking calendars and dispatch | Dates are agreed directly |
| Automated guarantees of quality | Clients judge from clearly explained trust signals |
| SMS and USSD | Smartphone web first; reconsider once that is validated |

Also excluded: a large admin suite beyond what safety needs, and category-specific workflows.

### Where contact requests fit

The app already lets a client send a worker a short message with an optional preferred date, which the worker can accept or decline. **This stays in v1 as a contact method only (D1).** Accepting one means the worker is willing to talk. It is not a booking or a contract, and the wording in the app must not suggest otherwise. We will not add calendars, availability, pricing or job tracking to it.

## Pilot success measures

Registrations and page views alone do not show success. The pilot asks whether SemaKazi creates credible profiles and useful connections.

| Measure | Question | How it is measured |
| --- | --- | --- |
| Activation | Do workers finish a useful profile? | Workers with a complete profile ÷ workers who activated one |
| Evidence quality | Do profiles show real work? | Active profiles with at least one meaningful work example ÷ active profiles |
| Discovery | Do searches lead to relevant workers? | Searches followed by a profile view ÷ all searches |
| Contact intent | Do profiles lead to contact? | Profile views followed by a call, WhatsApp tap or contact request ÷ all profile views |
| Client confidence | Did the information help clients choose? | Clients who say it helped ÷ clients asked, by short survey or interview |
| Worker value | Do workers get enquiries beyond their usual network? | Workers reporting at least one such enquiry ÷ workers asked |
| Trust and safety | Is the platform safe, and do we respond? | Number of reports, confirmed fake reviews and impersonation attempts, and median time to resolve |
| Retention | Do workers keep using it? | Workers who update their profile or add work in a later month ÷ workers with an active profile at the start |

### Pilot definitions

- **Complete profile:** has a name, service, location, bio, at least one working way to make contact, and at least one work example.
- **Active profile:** a professional profile that is switched on, publicly visible and not hidden by moderation. It does not have to be complete.
- **Meaningful work example:** a photo that displays correctly, relates to the worker's service and has a caption describing the job. A team member checks this by hand during the pilot. It does not confirm who did the work.

### Targets and data collection

**Targets:** there are no numeric targets yet. We set them after a baseline from the first pilot users, not before.

**Data collection:** the app does not record searches, profile views or contact taps today. Simple, privacy-respecting counting must be in place before the pilot starts, without storing more personal data than these measures need. A contact tap shows intent only; it does not show that a job took place.

## Current state

The product improves the existing application; it is not a rewrite. The main gaps between this PRD and the code are:

| Requirement | Today | Issue |
| --- | --- | --- |
| One account for both roles | Each account is permanently a fundi or a client | #57 |
| Account recovery | None | #57 |
| Configurable categories | Trade is free text | #58 |
| Photo upload | Workers paste a web link | #61 |
| Endorsements from other workers | Any logged-in user can endorse | #59 |
| Trustworthy reviews | One client can post many reviews of the same worker, and any user can hide a review by reporting it | #59, #60 |
| Reporting and moderation | Reviews only, with no admin screen | #60 |
| Contact preference and privacy | None. The API makes every phone number public, including clients' | #60 |
| Honest trust wording | The home page says "SKILL VERIFIED", and the client dashboard says "verified fundi" | #55, #56 |
| Contact request wording | The app says "job request" and "Accepted" | #56 |
| WhatsApp sharing previews | None | #56 |
| Pilot measurement | None | #63 |

## Ready for pilot when

- [ ] One account can act as a client and activate a professional profile.
- [ ] A worker can sign up, complete a profile and upload a photo using only a phone.
- [ ] Anyone can search the six launch categories and open a profile without an account.
- [ ] A shared profile link opens correctly from WhatsApp on a phone.
- [ ] Contact works, and respects the worker's preference.
- [ ] Every trust signal is shown with its limits, and nothing implies certification.
- [ ] Reports reach a person who can act on them.
- [ ] High-priority findings in both audits are resolved.
- [ ] The app runs over HTTPS with persistent storage, and a backup has been restored successfully.
- [ ] The pilot measures above can be collected.

## Open questions

| Question | Decide in |
| --- | --- |
| How do we confirm that a review comes from a real interaction? | #55 |
| How do we handle disputes, defamatory reviews and stolen photos? | #55 |
| How do we show contact details while limiting spam and privacy risks? | #55 |
| What is the smallest moderation process the team can run reliably? | #55 |
| How will storage, backups and recovery work in production? | #62 |
| Which town, neighbourhood or county should host the pilot? | #63 |
| How do we support workers with little data, older phones or low digital confidence? | #56, #63 |
