# Crawford's Fishing — SEO, booking & trust fix plan

> **For agentic workers:** Implement task-by-task only after explicit execute approval. This is a **live Squarespace** business site (`crawfordsfishing.com`), not an app repo. There is no local codebase to ship. Validate by opening the live URL on phone + desktop after each publish.

**Goal:** Stop the online-booking slide by fixing trust signals Google uses in 2025–2026, making booking finish online, and proving the guide is still active.

**Architecture:** Work outside git. Primary surfaces: Squarespace Site Settings + pages, Google Business Profile (GBP), Google Search Console, a booking/deposit tool (Square Appointments / Acuity / FishingBooker), and a light content cadence (fishing reports + reviews). No rebuild required unless Squarespace 7 template blocks mobile booking later.

**Tech Stack:** Squarespace 7 (existing), Google Business Profile, Search Console, Square (or FishingBooker), Facebook (existing), optional Instagram.

## Global Constraints

- One phone, one email, one address (NAP) everywhere — no exceptions.
- Prefer **real** Justin-authored fishing reports over AI blog farms (Google scaled-content / helpful-content rules).
- Do not buy backlinks or stuff keywords.
- Publish Squarespace changes only after a phone screenshot check of Book + Rates + Contact.
- No git commit/push/ship unless the human asks (Dennis ship gate).
- Keep language on the site plain enough for first-time anglers and DFW weekend visitors.

---

## File / surface map (what you edit)

| Surface | Job |
| --- | --- |
| Squarespace → Settings → Business Information | Canonical name, phone, email, address, hours |
| Squarespace → Settings → Language & Region / SEO (per page) | Titles, meta descriptions |
| Squarespace → Pages (Home, Book, Rates Lake Fork, Rates Falcon, FAQ, Captain, Reports, Gallery) | Copy, CTAs, forms, images |
| Squarespace → Settings → Advanced → Code Injection (header) *optional* | Extra LocalBusiness / FAQ JSON-LD if built-in schema stays wrong |
| Google Business Profile | Maps pack + AI Overview local trust |
| Google Search Console | Indexing, AI Overview impressions later |
| Booking tool (Square / Acuity / FishingBooker) | Calendar + deposit |
| Review pipeline (text template) | Steady Google review velocity |
| Facebook + Instagram | Proof of life + traffic |

---

## Success criteria (definition of done)

- [ ] One phone and one email on website footer, Book page, GBP, Facebook, schema.
- [ ] GBP map pin sits on Lake Fork / Yantis area, not Pennsylvania.
- [ ] Visitor can pick a date and pay the $150 deposit online (site or FishingBooker) without waiting for email.
- [ ] At least one fishing report dated in the current month; Reports page no longer ends in 2019-only content.
- [ ] Homepage + Rates + Book titles include “Lake Fork” (and Falcon where relevant) + guide intent.
- [ ] FAQ answers license, gear, meet-up, cancel, deposit in short clear paragraphs.
- [ ] 5+ new Google reviews in the first 60 days after ask-for-review starts (stretch; track weekly).
- [ ] Phone smoke: Book Now visible, form or calendar usable, no cut-off CTA on iPhone Safari.

---

## Phase A — Lock the facts (Days 1–2)

### Task A1 — Pick the canonical NAP

**Why:** Google and AI Overviews cross-check name/address/phone. Two phones and a wrong map pin make the business look unreliable or closed.

**Steps**

1. Sit with Justin. Write on one sticky note:
   - Legal/public name: `Crawford's Fishing`
   - Phone: choose **either** `972-765-9844` **or** `903-330-6648` (keep the one he actually answers)
   - Email: prefer `book@crawfordsfishing.com` if Squarespace/Google Workspace can create it; else keep Yahoo temporarily but plan migration
   - Address line for GBP: real service-area address he is allowed to show (home if OK, or marina meet note + service area “Lake Fork / Yantis, TX”)
2. Save that sticky as `NAP-CANONICAL.txt` in this repo or a shared Drive note. Never invent a second version.
3. List every place that must match: Squarespace Business Info, every page that shows phone, site footer, Facebook About, GBP, FishingCharterFinder / other directories, Instagram bio, email signature, boat/truck magnets.

**Validate:** Second person reads sticky vs Book page vs GBP preview — three match exactly (punctuation of phone can be `972-765-9844` everywhere).

**Rollback:** Keep old numbers written down; if wrong phone chosen, swap back within 24h and re-edit all surfaces same day.

---

### Task A2 — Fix Squarespace Business Information + map

**Steps**

1. Squarespace → Settings → Business Information (or equivalent in 7.0).
2. Set phone, email, address to canonical NAP.
3. Open the map pin UI. Search `Yantis, TX 75497` / Lake Fork. Drag pin to a sensible public point (marina he uses often or town). Confirm lat/long are Texas (~32.9 N, ~95.5 W), **not** ~40.3 N, ~80 W.
4. Set hours to real guide availability (e.g. “by appointment”) rather than meaningless “Open all day” if that confuses Maps.
5. Save. Hard-refresh the live Contact / Book page.

**Validate:** View page source or browser inspect of JSON-LD / Business Info — telephone and address match sticky. Open Google Maps search for the business later in Phase B.

**Rollback:** Revert Business Information fields to previous values from sticky backup.

---

### Task A3 — Strip conflicting phone from site description / SEO text

**Steps**

1. Squarespace → Settings → SEO / site description (the blurb that still mentioned `(903)-330-6648` in structured data).
2. Rewrite to one short paragraph with **only** the chosen phone, Lake Fork + Falcon, Justin Crawford.
   - Example: `Justin Crawford guides trophy bass trips on Lake Fork (spring–fall) and Falcon Lake (winter). Book at 972-765-9844 or online.`
3. Search site for the retired phone (`Site search` or manual page scan). Replace or delete every hit.

**Validate:** Site search for the retired number returns zero pages.

---

## Phase B — Google Business Profile + Search Console (Days 2–5)

### Task B1 — Claim / recover GBP

**Steps**

1. Go to [Google Business Profile](https://business.google.com) signed into Justin’s Google account.
2. Find or create `Crawford's Fishing`, Yantis / Lake Fork.
3. Complete verification (postcard, phone, or video — follow Google’s prompt).
4. If a duplicate listing exists, request merge/support; do not leave two competing profiles.

**Validate:** “Owner” or “Manager” shows on the profile. Maps listing editable.

**Gate (high risk):** Do not create a second profile if one already exists — duplicates split reviews and tank local pack.

---

### Task B2 — Complete GBP for 2026 local + AI Overview signals

**Steps**

1. Primary category: closest match (e.g. Fishing charter / Fishing guide). Add secondary only if accurate.
2. Services: Full day Lake Fork, Half day Lake Fork, Extended half day, Falcon Lake trips, Tournament pre-fish (if offered).
3. Description: 750 characters max, written by Justin, first-person OK, include lakes + phone once + “book online”.
4. Attributes: what applies (wheelchair? — only if true).
5. Upload 10+ **new** photos: boat, Justin, recent fish, clients (permission), launch.
6. Cover photo: clear trophy bass or boat-on-Fork, not a logo-only crop.
7. Products or Services with prices matching the website rates pages.
8. Booking link: after Phase C, set to calendar or Book page URL.
9. Messaging: turn on if Justin will answer same day.
10. Q&A: seed real answers (license, deposit, what included) so bad answers don’t get invented.

**Validate:** Profile completeness checklist in GBP shows no major red gaps. Friend searches `Lake Fork fishing guide` from a phone in Emory/Yantis area (or use a Maps rank grid tool later) and can find the listing.

---

### Task B3 — Review velocity system

**Steps**

1. Create a short text Justin sends after every trip:
   - `Thanks for fishing with me today — if you had a good time, a Google review helps a lot: [short GBP review link].`
2. Get the review link from GBP → Ask for reviews → copy short URL.
3. Habit: send within 2 hours of dock.
4. Reply to every Google review within 48 hours (thank + one specific detail).
5. Optional: also ask for FishingBooker / Facebook review after Google (Google first).

**Validate:** Spreadsheet with date / client / asked? / review live? — aim for ongoing drip, not one blast.

**Do not:** Buy reviews or offer “discount for 5 stars” (policy risk).

---

### Task B4 — Google Search Console

**Steps**

1. Add `https://crawfordsfishing.com` property (Domain or URL prefix). Verify via Squarespace DNS or meta tag.
2. Submit `https://crawfordsfishing.com/sitemap.xml`.
3. Inspect homepage, Book, Rates, Reports URLs → Request indexing after major edits.
4. Later: watch Performance + any AI Overview / AI Mode reporting Google rolls out.

**Validate:** Property verified; sitemap processed without hard errors.

---

## Phase C — Booking that finishes (Days 3–10) — biggest conversion fix

### Task C1 — Choose booking path

Pick **one** primary path (recommended order):

| Option | Pros | Cons |
| --- | --- | --- |
| **C1a Square Appointments / Acuity + $150 deposit** embedded on Book page | Keeps brand on crawfordsfishing.com | Setup time; Justin must block calendar |
| **C1b FishingBooker listing** | Anglers already compare guides there; deposit + calendar | Marketplace fee; must keep rates in sync |
| **C1c Both** | Max reach | Two calendars to manage — only if Justin is disciplined |

**Recommendation:** Start **C1a** for owned booking + **C1b** if he wants discovery; if only one, prefer marketplace **or** Square based on whether problem is “can’t be found” vs “found but don’t finish.” If both discovery and conversion are weak, do Square first for conversion on existing traffic, then FishingBooker.

**Validate:** Decision written on sticky with owner + go-live date.

---

### Task C2 — Implement online deposit + calendar (Square path)

**Steps**

1. Create Square (or Acuity) account with business name matching NAP.
2. Create services matching rates:
   - Lake Fork Half Day (1–2 pax) $350 + deposit $150
   - Lake Fork Full Day (1–2 pax) $550 + …
   - Third-person add-ons as separate line items or notes
   - Falcon Lake equivalents
3. Sync Google Calendar Justin already uses (or create one).
4. Set buffers (travel/weather) and earliest booking window.
5. Enable deposit: $150 due at booking; balance due day-of (card or cash — state clearly).
6. Cancellation rules: align Lake Fork and Falcon policies into **one** plain-English policy (today they differ — confusing).
7. Squarespace Book page (`/fishing-lake-fork-book-now`):
   - Headline: Book a Lake Fork / Falcon trip
   - Phone click-to-call
   - Embed booking widget **above** the old contact form
   - Keep form only as backup (“prefer email? use form”)
8. Homepage “Book Now” and nav Book link → this page.
9. Test a $1 or real deposit with Justin’s card, then refund.

**Validate:**

- Phone + desktop: complete a test booking end-to-end.
- Confirmation email arrives.
- Deposit appears in Square.
- Cancel/refund works once (document how).

**Rollback:** Remove embed; restore form-only Book page; pause Square availability.

**Gate:** Do not advertise “Book online” in GBP until test booking succeeds.

---

### Task C3 — FishingBooker (optional parallel)

**Steps**

1. Create captain profile; rates match site.
2. Upload fresh photos; write bio from Captain page (first person).
3. Turn on calendar; mirror blocked dates from Square.
4. Link from website footer: “Also book on FishingBooker”.
5. Reply to marketplace messages within a few hours (ranking/behavior).

**Validate:** Listing live; one test inquiry or booking; rates equal site ± fee disclosure.

---

## Phase D — On-page SEO for 2026 (Days 5–14)

*Aligned with helpful content + AI Overview citation: clear answers, real experience, no thin spam.*

### Task D1 — Page titles and meta descriptions

For each key page, set SEO title + description in Squarespace page settings:

| Page | Title (aim ≤ ~60 chars) | Meta description idea |
| --- | --- | --- |
| Home | Lake Fork Bass Fishing Guide \| Crawford's Fishing | Justin Crawford guided trophy bass trips on Lake Fork & Falcon Lake. Rates, what’s included, book online. |
| Book | Book a Lake Fork Fishing Trip \| Crawford's Fishing | Check dates, pay your $150 deposit online, or call [phone]. |
| Lake Fork rates | Lake Fork Guide Rates \| Half & Full Day | Prices for 4, 6, and 8 hour trips, deposit and cancel policy. |
| Falcon rates | Falcon Lake Guide Rates \| Crawford's Fishing | Winter Falcon Lake bass guide rates, deposit, what’s included. |
| Captain | Justin Crawford \| Lake Fork Fishing Guide | Meet your guide — Lake Fork local, year-round guiding. |
| FAQ | Lake Fork Guide FAQ \| License, Gear, Lodging | Fishing license, what to bring, where to stay, meet-up. |
| Reports | Lake Fork Fishing Reports \| Crawford's Fishing | Current patterns, baits, and conditions from the boat. |

**Validate:** Google search `site:crawfordsfishing.com` after re-index; titles look human, not keyword spam.

---

### Task D2 — Homepage rewrite (one job: trust + book)

**Steps**

1. Hero: keep strong fish photo; change copy to clear promise:
   - Line 1: Lake Fork & Falcon Lake bass guide
   - Line 2: Trophy trips with Justin Crawford
   - Button: Book dates / Call [phone]
2. Above the fold on mobile: phone + Book must be fully visible (no cut-off).
3. Short proof strip: “Guiding Lake Fork spring–fall · Falcon in winter · Rods & lures available”
4. One testimonial with full first name + year if possible.
5. Remove dead weight that doesn’t help book (excess sponsor logos can move lower).

**Validate:** iPhone Safari screenshot of first screen — Book and phone readable without sideways scroll.

---

### Task D3 — Rates pages clarity + one cancel policy

**Steps**

1. Put prices in a simple list near the top (what Google/AI can quote).
2. “What’s included” bullets: rods optional, lures, life jackets, teaching.
3. Deposit: $150 within X / now due at online checkout.
4. Merge cancel rules into one section used on both lakes (or clearly label differences in one table).
5. CTA button to Book page under prices.

**Validate:** Friend unfamiliar with fishing can answer “what does a full day cost for 2 people?” in 10 seconds.

---

### Task D4 — FAQ upgrade for AI citation

**Steps**

1. Keep existing FAQ topics; rewrite answers to 2–4 short sentences each (quotable).
2. Add: How do I book? How does the deposit work? What if weather cancels? Kids? Experience level?
3. Update license fee numbers from current TPWD site (don’t leave stale 2019-era prices).
4. Optional: FAQPage schema via Squarespace FAQ block or header JSON-LD matching visible text **exactly**.

**Validate:** Rich Results Test / schema validator if custom JSON-LD added. Visible FAQ text matches schema.

---

### Task D5 — Image alt text and compression

**Steps**

1. Replace alts like `Lake_Fork_Fishing_73.jpg` with `Angler holding largemouth bass on Lake Fork with Justin Crawford`.
2. Prefer Squarespace’s built-in loading; don’t upload 10MB originals when 1500px wide is enough.
3. Gallery: add 2025–2026 photos at top; archive older below.

**Validate:** Spot-check 10 images; alts descriptive; Gallery shows recent first.

---

## Phase E — Fresh experience content (ongoing; start Week 2)

### Task E1 — Fishing reports reboot

**Steps**

1. Post a new report **this week** even if short (200–400 words): lake, dates, depths, baits, water temp, honesty about tough days.
2. Byline: Justin Crawford. Show publish date.
3. Cadence: 2–4 posts/month in season; 1/month off-season (Falcon).
4. End each report with Book CTA + phone.
5. Share to Facebook/GBP post/Instagram with link.

**Validate:** `/fishing-report` shows a post dated current year at top. Sitemap lastmod updates.

**Do not:** Bulk-generate 30 AI posts. That fights Google’s spam / scaled-content policies.

---

### Task E2 — Captain page EEAT

**Steps**

1. Keep origin story; add: years guiding, lakes, what a day feels like, safety, who trips are for.
2. Recent photo of Justin.
3. Link to reports + book.

**Validate:** Reader knows who is responsible for the advice on the site.

---

## Phase F — Distribution & business growth (Weeks 2–6)

### Task F1 — Social proof of life

1. Instagram (or revive) `@…` with weekly catch clips; bio link to Book.
2. Facebook page already linked — post weekly, reply to comments.
3. GBP posts weekly (can reuse IG photo).

### Task F2 — Local partnerships

1. Visit 2–3 lodges/marinas from FAQ list; leave cards; ask for preferred-guide referral.
2. Offer “guest stays with us → guide discount code” if lodge wants reciprocity.

### Task F3 — Past client reactivation

1. Export emails/texts from old trips (where allowed).
2. One honest message: spring dates open, book link, no spam blast weekly.

### Task F4 — Offer packaging

1. Gift certificate PDF/Square item.
2. “DFW weekend” blurb: where to stay + book guide (links FAQ lodging).

---

## Phase G — Measure (Day 1 setup, review Day 30 / 60)

### Task G1 — Tracking sheet

Columns: week | GBP calls | GBP direction requests | site form submits | Square bookings | FishingBooker bookings | new Google reviews | new report posted?

### Task G2 — 30-day review

- If traffic OK but bookings low → improve Book UX / deposit friction.
- If traffic low → GBP + reports + FishingBooker + titles.
- If calls up but site flat → phone CTA winning; still fix site for after-hours bookers.

---

## Bite-sized execution checklist (copy/paste)

- [ ] A1 Canonical NAP sticky
- [ ] A2 Squarespace Business Info + map pin Texas
- [ ] A3 Remove retired phone everywhere
- [ ] B1 GBP claimed
- [ ] B2 GBP complete + photos
- [ ] B3 Review ask text live
- [ ] B4 Search Console + sitemap
- [ ] C1 Booking path chosen
- [ ] C2 Test deposit booking works
- [ ] C3 FishingBooker optional
- [ ] D1 Titles/metas
- [ ] D2 Homepage mobile CTA
- [ ] D3 Rates + one cancel policy
- [ ] D4 FAQ refresh
- [ ] D5 Alts + fresh gallery
- [ ] E1 First new fishing report
- [ ] E2 Captain page polish
- [ ] F1–F4 distribution as capacity allows
- [ ] G1 Tracking sheet
- [ ] G2 Day-30 readout

---

## High-risk gates summary

| Step | Risk | Validation | Rollback |
| --- | --- | --- | --- |
| B1 GBP create | Duplicate listing | Search Maps for existing before create | Support merge; don’t post to wrong profile |
| C2 Online payments | Money / customer trust | Live test book + refund | Remove embed; form-only |
| D4 Custom schema | Wrong NAP in JSON-LD | Must match visible NAP | Delete injection |
| E1 Content cadence | Spammy AI bulk | Human-authored only | Unpublish thin posts |
| A2 Hours / address public | Privacy | Justin OK with shown address | Service-area-only GBP |

---

## Assumptions

- Justin can answer the chosen phone and will block a calendar weekly.
- Squarespace plan allows form + embed (or code block).
- Primary market is DFW / East Texas anglers booking Lake Fork, plus winter Falcon.
- Repo stays documentation-only unless a rebuild is later approved.

## Open questions (answer before execute)

1. Which phone is the keeper?
2. Owned calendar (Square) vs FishingBooker first vs both?
3. Is the booking drop mostly fewer **calls**, fewer **form emails**, or both?
4. OK to show a precise address on Google, or service-area only?
