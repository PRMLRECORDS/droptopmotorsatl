# GO LIVE — droptopmotorsatl.com

**Status as of 2026-07-28:** DNS is correct. The site is committed and deploy-ready.
**Nothing is deployed yet** — the Render service doesn't exist, so the domain currently serves
nothing (SSL error). Two steps below and it's live.

---

## Where things actually stand

| Piece | Status |
|---|---|
| Domain owned (Namecheap, expires 2027-07-26) | ✅ |
| DNS pointed at Render — `A @ → 216.24.57.7 / .15`, `CNAME www → droptopmotorsatl.onrender.com` | ✅ verified live |
| Email forwarding (MX + SPF) intact | ✅ verified live |
| Site built, tested, brand-locked | ✅ |
| Git repo committed locally (37 files, 12.6 MB) | ✅ |
| **GitHub repo** | ❌ needs creating |
| **Render static site named `droptopmotorsatl`** | ❌ needs creating |
| SSL certificate | ⏳ Render issues it automatically once the service + domain exist |

The DNS is already pointing at a Render service name that has to match **exactly**:
`droptopmotorsatl`. Name the Render service anything else and the `www` CNAME won't line up.

---

## Step 1 — Push to GitHub

The repo is committed and waiting. Create an empty repo at
`https://github.com/PRMLRECORDS/droptopmotorsatl` (no README, no .gitignore — this repo already has
its own history), then:

```powershell
cd "C:\Users\User\Desktop\PRML_STUDIO\droptopmotorsatl.com"
git remote add origin https://github.com/PRMLRECORDS/droptopmotorsatl.git
git push -u origin main
```

## Step 2 — Create the Render static site

1. Render dashboard → **New** → **Static Site** → connect the `droptopmotorsatl` repo.
2. **Name it exactly `droptopmotorsatl`** (this is what the DNS expects).
3. Publish directory: `.` — there's no build command; `render.yaml` in the repo already sets the
   caching headers and the `/card` → `/card.html` rewrite.
4. Once it deploys, go to **Settings → Custom Domains** and add both:
   - `droptopmotorsatl.com`
   - `www.droptopmotorsatl.com`
5. Render verifies against the existing DNS and issues SSL within a few minutes.

## Step 3 — Verify

```powershell
# should return 200 with the event page title
Invoke-WebRequest https://droptopmotorsatl.com -UseBasicParsing | Select-Object StatusCode
Invoke-WebRequest https://droptopmotorsatl.com/card.html -UseBasicParsing | Select-Object StatusCode
```

Then tap one NFC keychain to confirm it lands on the card page over HTTPS.

---

## Adding Stripe (drop-in, once the key arrives)

Everything is staged so this is a small, contained change — no redesign needed.

**What's needed:** the client's Stripe **publishable key** (`pk_live_…`) plus two Payment Links or
Price IDs created **in their Stripe account** — $25 vehicle entry, $50 vendor booth. Use their
account, not PRML's, so funds land with them directly.

**Fastest path (no code, ~10 minutes):** create the two Payment Links in their Stripe dashboard, then
swap the Tally URLs for the Stripe URLs in three places:

| File | Buttons to repoint |
|---|---|
| `index.html` | Hero "Register Your Ride — $25", Show Your Ride card, Vendors card, Details section CTAs |
| `card.html` | "Register My Ride — $25" and "Vendor Booth — $50" |

Keep the Tally forms in the flow — Stripe Payment Links can redirect to the Tally form after payment,
so you still collect the vehicle details (year/make/model, club, build notes) that Stripe won't ask
for. Order: **pay → redirect to form → done.**

**Cleaner path:** Stripe Checkout embedded on the site so payment and vehicle details are one flow
with a real "PAID" confirmation screen. About half a day's work.

**Meanwhile:** both forms already ask *"How would you like to pay?"* with a **"Card — send me a
payment link"** option. Everyone who picks that is your first billing batch the moment Stripe is
connected — none of the registrations collected before then go to waste.

---

## Eventbrite

Point the Eventbrite listing at `https://droptopmotorsatl.com` — but publish Eventbrite **after** the
site is live, so nobody clicks through to a dead domain. Details to reuse in the listing:

- **Title:** 4th Annual Central United Methodist Church Men's Car & Bike Show
- **Presented by:** Drop Top Motors Atlanta
- **When:** Saturday, September 26, 2026 · 10:00 AM – 2:00 PM EDT
- **Where:** Central United Methodist Church, 501 Martin Luther King Jr. Dr. SW, Atlanta, GA 30314
- **Admission:** Free for spectators
- **Show vehicle:** $25 (includes a free meal voucher)
- **Vendor booth:** $50
- **Cover image:** `assets/img/promo-poster.png`
- **Video:** `assets/video/dtm-promo.mp4` (33s)

If Eventbrite is also selling entries, decide which channel owns the money before both go live — you
don't want Eventbrite fees on some registrations and Stripe on others without knowing which is which.

---

## Redeploying later

Render auto-deploys on push to `main`:

```powershell
cd "C:\Users\User\Desktop\PRML_STUDIO\droptopmotorsatl.com"
git add -A
git commit -m "your message"
git push
```
