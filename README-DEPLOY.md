# droptopmotorsatl.com — Demo Site

Built for **Drop Top Motors Atlanta** by PRML RECORDS. Static site, no build step, no database.
Drop the folder on a host and it works.

**The event:** 4th Annual **Central United Methodist Church Men's Car & Bike Show**, hosted by
Drop Top Motors Atlanta. Saturday, September 26, 2026 · 10 AM – 2 PM · Central UMC, Atlanta.

**Pricing on the site:** $25 per vehicle (includes a free meal voucher) · $50 per vendor booth ·
free admission for spectators.

---

## What's in here

| File | What it is |
|---|---|
| `index.html` | Main event page — announcement, three sign-up lanes, promo film, gallery, **About the dealership**, details |
| `card.html` | **The tap page.** Big-thumb mobile page for the NFC keychains. This is the URL you write to the tags. |
| `404.html` | On-brand "wrong turn" page |
| `css/style.css` | All styling. Brand colors + the three supplied fonts are locked in here. |
| `assets/video/hero-loop.mp4` | 21s silent looping hero clip (autoplays muted) |
| `assets/video/dtm-promo.mp4` | 33s promo film — intro card, 6 montage cuts, lower-third, outro with pricing, music |
| `assets/img/still-*.jpg` | 8 gallery stills pulled from last year's footage |
| `assets/img/logo-*.png` | Logo: transparent, white-plate, and square (favicon) versions |
| `assets/img/qr-*.png` | Print-ready QR codes (see below) |
| `assets/car-bike-show-2026.ics` | Calendar file for the "Save the Date" button |
| `assets/fonts/` | Satisfy, Montserrat Alternates, Geist Mono (self-hosted WOFF2, no Google dependency) |
| `.htaccess` | Namecheap/cPanel config — HTTPS redirect, MIME types, caching, security headers |
| `robots.txt` / `sitemap.xml` | Search engine basics |

---

## Brand lock

**Colors**
- `#AF1B1D` — primary red (headlines, buttons, logo)
- `#FCFCFC` — white background
- `#220901` — chocolate (body text, dark sections, checkered flag)
- `#D8973C` — gold accent (pinstripes, kickers, vendor button, "coming soon" plate)

**Fonts** — as supplied:
- **Satisfy** → major titles only ("The drop tops are coming back out.", "Atlanta's premiere drop top dealership.")
- **Montserrat Alternates** → subtitles, headings, buttons
- **Geist Mono** → body text, subtext, spec-sheet rows

Red text on white is the base. Gold and chocolate are sprinkled as accents — except the film section
and the "coming soon" plate, which flip to chocolate on purpose so they pop.

---

## Deploying to Namecheap (cPanel shared hosting)

**Domain status (checked 2026-07-27):** `droptopmotorsatl.com` is **registered and owned** — created
2026-07-26, currently resolving to `162.255.119.10` (a Namecheap parking page). Domain is done; it
just needs hosting + these files.

1. **Add hosting.** If there's no hosting plan on the account yet, add one in Namecheap and let the
   domain point at it (Namecheap-hosted domains usually auto-wire). If hosting lives elsewhere, set
   the nameservers in Namecheap → Domain List → `droptopmotorsatl.com`.
2. **Upload.** cPanel → File Manager → `public_html/`. Upload the *contents* of this folder
   (so `index.html` sits directly in `public_html`, not in a subfolder).
   - Enable "Show hidden files" in File Manager settings so `.htaccess` uploads and stays.
3. **Turn on SSL.** cPanel → SSL/TLS Status → run AutoSSL for the domain. The `.htaccess` already
   forces HTTPS once the cert exists.
4. **Test:** `https://droptopmotorsatl.com` and `https://droptopmotorsatl.com/card.html`

If you'd rather host free: this folder drops straight onto Netlify or Cloudflare Pages as-is —
just point the Namecheap DNS at them.

---

## The NFC keychains

Write this URL to every tag:

```
https://droptopmotorsatl.com/card.html
```

Use an NFC writing app (NFC Tools on Android, or NFC Tools / Shortcuts on iPhone) and write a
**URL/URI record**. Lock the tag afterward if you don't want it overwritten.

When someone taps, they land on one mobile screen with the date, the two prices side by side, the
free-meal-voucher callout, a looping clip, and then: **Register My Ride — $25**, **Vendor Booth —
$50**, **Get Directions**, **Save the Date**, **Full Event Site**, and a native **Share** button.

**QR backups** (for flyers, table tents, or anyone whose phone won't tap):
- `assets/img/qr-card.png` → the tap page, with logo in the middle
- `assets/img/qr-register.png` → straight to vehicle registration
- `assets/img/qr-vendor.png` → straight to the vendor application

All three are verified to scan.

---

## The sign-up forms (Tally)

| Form | URL | Button |
|---|---|---|
| Register Your Ride | https://tally.so/r/xXEpdd | "Register My Ride" |
| Vendor Application | https://tally.so/r/Npv6A0 | "Apply for a Booth" |

Both are **published and live** in the PRML Tally workspace, styled in Drop Top Motors red/white,
and both state the fee and the meal voucher up front. Responses land in Tally.

Two Tally settings worth flipping in the dashboard (needs the account owner):
- **Notifications → Email me on new submission** — so registrations don't sit unseen
- **Integrations → Google Sheets** — if the owner wants a live roster spreadsheet

### Payment: intent-capture now, Stripe later (confirmed approach)

**The client has no Stripe account yet**, so the site deliberately takes **no money**. Both forms
capture the *intent* to register and pay, and say plainly: *"This form reserves your spot — you're
not being charged right now."*

Each form ends with a required question — **"How do you want to handle the $25 / $50 fee?"**:
- I'll pay at check-in on show day
- **Send me a payment link when online payment goes live** ← this is the list to bill first
- I've already paid — I'll note how below

That answer is the useful one. When Stripe is connected, everyone who picked option 2 gets a link,
and none of the earlier registrations are wasted.

#### Phase 2 — wiring Stripe when the account exists

Once the church/dealership has a Stripe account, we need **their** API keys — not PRML's, so the
money lands in their account directly and PRML never holds their funds. Then either:

- **Fastest:** create two Stripe Payment Links ($25 vehicle, $50 booth) in their account and drop
  them into the forms' thank-you pages and onto the site's buttons. No code.
- **Cleanest:** Stripe Checkout on the site itself, so registration and payment are one flow and the
  site can show a real "PAID" confirmation.

To move on this, get from them: the Stripe account email, and either an invite to the account or a
restricted API key. **Do not connect the Tally workspace's Stripe** — that's PRML's, and it would
route church money through PRML.

---

## Event details — CONFIRMED by the owner (2026-07-27)

The event name, the church, and the address were all confirmed correct. These are locked:

| Detail | Value |
|---|---|
| Event | 4th Annual Central United Methodist Church Men's Car & Bike Show |
| Host | Drop Top Motors Atlanta |
| Date / time | Saturday, September 26, 2026 · 10 AM – 2 PM |
| Venue | Central United Methodist Church, 501 Martin Luther King Jr. Dr. SW, Atlanta, GA 30314 (corner of MLK & Northside) |
| Vehicle entry | $25 — includes a free meal voucher |
| Vendor booth | $50 |
| Spectators | Free |

Supporting research also surfaced these, still worth a sanity check since they came from prior-year
listings rather than the owner: the event features music, food, vendors, and **trophies**; church
phone is (404) 524-4263. An event contact appears on prior-year listings — James Gordon,
(404) 694-9865, CentralUMCMen@gmail.com — **kept off the live site** since publishing someone's
personal number is the church's call.

---

## Still to fill in

1. **Instagram handle.** `card.html` has a commented-out Follow button ready — search
   `Add Instagram button here` and drop in the handle. Same for the footer if they want it.
2. **Stripe keys** when the account exists — see Phase 2 above.
3. **Dealership contact.** The About section says a physical location is "coming soon" but there's no
   phone, email, or inventory link for Drop Top Motors itself. Worth adding a "Get on the list" email
   capture so the coming-soon announcement has an audience — I can wire that to a third Tally form.
4. **Trophy categories.** The event gives trophies; if there are named classes (Best Paint, Best Bike,
   Best of Show), listing them on the page drives registrations.
5. **DNS** — see `DNS-INFO.md`. Two records once a host is picked.

---

## Footage credit

All video and stills come from PRML RECORDS' coverage of the **2025 Central UMC Men's Car & Bike
Show** (the "Phenomenal" piece on the PRML RECORDS media page). Drone footage by Drums Drones &
Dreams. Credit line is displayed under the promo film on the site.

---

*Site & film by PRML RECORDS · prmlrecords.com*
