# Frontend audit

**Date:** 2026-12-29
**Commit:** `d556f0f` (`main`)
**Scope:** `semakazi-frontend`: usability, small screens, accessibility and data use

## Summary

The main flows work, and **anyone can search and view fundi profiles without an account**. The pages are small (about 14 KB of our own files each), and with ordinary content every page fits a 320 px screen.

The biggest problems for people on phones and limited data are:

1. Fundis cannot upload a photo; they must paste a web link to one.
2. WhatsApp buttons are built incorrectly for numbers written the usual Kenyan way (`07…`).
3. New fundis are never asked for a phone number, so clients may have no way to call them.
4. Google Fonts make up over 80% of the data on a first visit and roughly double the wait for search results on a slow connection.
5. Tapping a submit button twice sends the request twice.

## Method

All frontend source was read. The pages were then run in headless Chrome against a local backend with demo data, at 320, 360 and 412 px wide. Accessibility was checked with axe-core on eight page states, plus a keyboard check of the home page. Slow connections were simulated at 400 kbps with 400 ms latency and a 4x slower processor.

Findings are **Reproduced** unless marked **Source**, which means established by reading the code only.

Not covered: real phones, Safari and iOS, Opera Mini, screen readers, enlarged text, the live site, and testing with real fundis or clients.

## Flow review

| Flow | Works | Main problems |
| --- | --- | --- |
| Search | Yes, without an account | Exact text matching only (H6) |
| Public profile | Yes, without an account | WhatsApp links (H2), missing contact (H3), blank badge counts (M1) |
| Sign up and log in | Yes | Phone not requested (H3), no password reset (M9), no return to the previous page (M4) |
| Fundi dashboard | Yes | No photo upload (H1), no save confirmation and lost text (M2) |
| Client dashboard | Yes | No save confirmation (M2) |
| Expired login | **No** | Dead end with no way forward (M3) |

Searching, filtering and opening a profile all worked with no login. Calling and WhatsApp are also available without one. Sending a request, reviewing and endorsing need an account, and opening the dashboard redirects to login.

## High priority

### H1. Fundis cannot upload photos

"Add proof of work" only accepts a web link. A fundi with job photos on their phone would have to host them elsewhere first, which puts the platform's main trust signal out of reach for many of them.

The form also accepts items that never display:

- **Video links:** the form asks for an "Image/video URL", but videos are loaded as images and hidden.
- **`http://` links:** accepted by the form, then left off the public profile (Source).

In both cases the fundi gets no warning.

**Fix:** Add photo upload from camera or gallery, shrinking images on the phone before sending. Until then, change the label to images only and require `https://`. Related: #61.

### H2. WhatsApp links fail for local phone numbers

**Source.** `waLink` in `pages/profile.html` only strips symbols, so `0711000010` becomes `wa.me/0711000010`. WhatsApp links need the country code: `wa.me/254711000010`. All the demo fundis use the `07…` format, and most real users probably will too. A number entered as `+254…` produced a correct link.

**Fix:** Convert `07…` and `01…` numbers to `254…`, ideally when the number is saved, and reject invalid ones.

### H3. New fundis may have no contact details

Sign-up never asks for a phone number, and nothing prompts for it later. A newly registered fundi's public profile had no call or WhatsApp button. Trade is also optional, and a fundi without one never appears in a trade search.

Visitors who are not logged in are not told that they could log in to send a request either.

**Fix:** Ask fundis for trade, location and phone at sign-up, and show a "complete your profile" prompt on the dashboard. Add "Log in to send a request" to public profiles.

### H4. Google Fonts slow every first visit

`css/style.css` loads three font families from Google with `@import`, which holds up the page until Google responds.

| Search page, slow connection (3 runs each) | With Google Fonts | Without |
| --- | --- | --- |
| First text appears | 2.3–2.9 s | 1.5–1.6 s |
| Results appear | 5.2–6.3 s | 2.3–2.5 s |

Fonts used about 85 KB, against about 14 KB for the site's own files. When Google Fonts was made to hang for 5 seconds, the home page stayed **blank for 5.2 seconds**.

**Fix:** Use system fonts, or host one small font file ourselves and load it without blocking.

### H5. Double taps send duplicates

Two quick taps on "Send request" created two job requests. No form disables its button or shows progress while sending, so on a slow connection people are likely to tap again. Reviews use the same pattern and the server allows repeats, so duplicates are likely there too (Source).

**Fix:** Disable the button and show "Sending…" until the server replies. Use one shared helper for all forms.

### H6. Search misses reasonable queries

| Search | Results |
| --- | --- |
| `electrician` | 2 |
| `electrican` (typo) | 0 |
| `fundi wa umeme` (Swahili for electrician) | 0 |
| `plumbing` | 0 (there was no plumber in the demo data, but `plumbing` would not match `Plumber`) |

Trade is free text at both sign-up and search, so the two sides may never match.

**Fix:** Offer a list of trades on both forms, with common Swahili and alternative names. Related: #58.

## Medium priority

| ID | Type | Finding | Fix |
| --- | --- | --- | --- |
| M1 | UX | Badge counts are blank: "Wiring Safety · " with no number. The API does not return the `endorsement_count` that the page expects. | Return grouped counts, or count them on the page. |
| M2 | UX | Saving a profile shows no confirmation. It also redraws the dashboard, which erased a half-typed caption in another form and lost keyboard focus. | Show "Saved" and update only what changed. |
| M3 | UX | With an expired login, the dashboard shows "Invalid or expired token" and no login link. Sessions last 7 days, so regular users will see this. | On a `401`, clear the session and go to login with a clear message. |
| M4 | UX | Logging in from a fundi's profile leads to the dashboard, so the client must find the fundi again. | Return to the previous page after login. |
| M5 | UX | With no connection, users see "Failed to fetch". | Say "No connection. Check your data and try again", with a retry button. |
| M6 | Mobile | A long link in a review or request stretches the page to about 660 px, so the whole page scrolls sideways. One user can break another's profile this way. | Add `overflow-wrap: anywhere` to cards. |
| M7 | Mobile | Navigation links are about 19 px tall, and the "Report" button is 28 px. At 320 px, "Log in" splits across two lines. | Make tap areas about 44 px tall and stop links breaking mid-phrase. |
| M8 | Performance | Every portfolio image loads at once at full size. All 10 test images loaded without scrolling. | Add `loading="lazy"` and dimensions now, and serve thumbnails with H1. |
| M9 | UX | There is no password reset, so a forgotten password means losing the account and its reviews (Source). | Related: #57. |
| M10 | Accessibility | Grey text has a contrast of 4.45:1 on white, 4.23:1 on the page background and 4.12:1 on ratings. The minimum is 4.5:1. Every page is affected, and it is worse in sunlight. | Use a solid darker grey instead of `opacity`. |
| M11 | Accessibility | Input borders have a contrast of 1.34–1.58:1. The minimum is 3:1, so fields are hard to see. | Darken `--color-border` for inputs. |
| M12 | Accessibility | Errors, search results and success messages are not announced to screen readers. | Add `role="alert"` to errors and `role="status"` to updates. |
| M13 | Trust | The home page says "SKILL VERIFIED" and "Every job leaves a client review behind". Neither is true: badges are peer opinions, and reviews are optional. | Reword to match what is actually checked. Related: #55. |

## Low priority

- **Buttons inside links:** each one takes two Tab presses and is invalid HTML. Style the link as a button instead.
- **Page structure:** no page has a `<main>` landmark or a skip link.
- **Form keyboards and autofill:** phone fields do not open the number pad, and no field sets `autocomplete`. Use `type="tel"` and suitable `autocomplete` values.
- **Zoom on iPhone:** inputs use 15.2 px text, and iOS zooms in on fields below 16 px (Source).
- **Deleting work:** "Remove" deletes a portfolio entry immediately, with no confirmation.
- **Past dates:** the preferred date field accepts them.
- **Page titles:** every profile is titled "Fundi profile — SemaKazi", and there are no preview tags for WhatsApp sharing. Related: #56.
- **Shareable searches:** filters are not saved in the page address, so a search cannot be shared.
- **Search size:** results have no page limit. 45 fundis came to about 11 KB, so this matters only as numbers grow.
- **Very old browsers:** `api.js` uses `??` and `replaceChildren`, which need roughly Chrome 86 or Safari 14. Older browsers would show pages with no menu or data (Source).
- **JavaScript off or not loaded:** pages show an empty form with no explanation.
- **Missing files:** `favicon.ico` returns a 404. So does `js/env.js` in local development, because the build creates it.

## What works well

- Labels are linked to every form field, and the page language and mobile viewport are set.
- Keyboard focus was visible on every link and button on the home page.
- Main buttons, headings and error text meet contrast requirements.
- Main buttons are 43 px tall, close to the 44 px target.
- Going back from a profile kept the search filter and results.
- There is no framework, and a page's own files compress to about 5–7 KB.

## Recommended order for Phase 2

1. **Quick fixes, no design needed:** H2, H4, H5, M1, M5, M6, M8, M10 and M11.
2. **Onboarding and search:** H3 and H6, together with the category work in #58.
3. **Photo upload:** H1, planned with #61 because it needs backend storage.
4. **Session and feedback:** M2, M3, M4, M9 and M12.
5. **During the redesign (#56):** M7, M13 and the low-priority items.
6. **Before calling it done:** test on a low-cost Android phone and an older iPhone, with a few real fundis and clients.
