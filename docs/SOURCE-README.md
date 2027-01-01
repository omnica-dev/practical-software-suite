# Practical Software Suite — 9 prototypes + hub — MVP demo

**Honest label:** MVP-functional demo/prototype. Fictional business, people, prices,
and reviews. No real customers, traction, sending, payments, or accounts.
Entries save **only in this browser** (localStorage) via the MVP bar at the top
of the page — use **View saved** to see saved submissions and **Clear saved
data** to wipe them. Do not enter real personal, health, or financial data.

## Run
Open `index.html` (hub with filter/search + empty state) or any prototype file directly. Keep the folder together so hub links work.

No build step, no server, no internet needed (external font links removed;
system font fallbacks). Works from disk or any static host; mobile layout included.

## Core workflow (works end-to-end)
- **home-care-ops.html** — applicant pipeline, credential checklist (persisted), open-shift post/claim; board state persists locally.
- **home-services-quote.html** — junk/lawn/snow/pest/moving quote modes with itemized totals, discounts, validated booking request.
- **document-chase.html** — per-mode client checklist with progress, staff dashboard/filter, nudge preview + copy; checklist state persists locally.
- **appointment-booking.html** — detailing/grooming/tattoo modes, package+add-ons, date/time slots, deposit math, validated booking.
- **bakery-catering.html** — cake builder, catering quote, food-truck menu; validated requests with reference codes.
- **community-ops.html** — hall rental calendar/quote, fundraiser tickets, training expiry, volunteer/church/sports scheduling.
- **credential-tracker.html** — industry modes, expiry buckets/search, add-record (added records persist locally), reminder preview.
- **landlord-ops.html** — maintenance request → triage board (board persists locally), lease/inspection expiry, action log.
- **senior-move-cleanout.html** — room-by-room quote range with breakdown, downsizing checklist (persisted), walkthrough request.
- Pitch kit preserved in `pitch-kit/` (ranking, PA outreach list, scripts, tracker) — internal material, not part of the demos.

## Accessibility / validation
Skip link, labeled fields, visible `:focus-visible` outlines, aria-live status,
`prefers-reduced-motion` support, 16px mobile inputs, inline validation with
error messages and `aria-invalid`, empty state in the saved-submissions panel.

## Known gaps before selling
Real backend/accounts, sending (email/SMS), payments, analytics/SEO, real branding/copy/photos, legal/privacy pages, and client-specific pricing/service area. Per-niche compliance (health/childcare/legal records), auth/roles, shared multi-user data, reminders, and payments all require a real pilot build. Prices are illustrative hypotheses.

## Tests
From the group folder: `node tests/run-tests.mjs` (structure, labels, links,
offline/no-secrets, inline-JS syntax, persistence/validator units, quote math).
Results are recorded in `../GROUP-STATUS.md` (suite: `../../GROUP-STATUS.md`).
