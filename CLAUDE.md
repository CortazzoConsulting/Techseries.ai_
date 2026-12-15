# TechSeries.ai — Claude Code Context

## Project
Single-file HTML SPA for TechSeries.ai — Atlanta's AI business event series.
Live at: https://techseries.ai
GitHub: cortazzoconsulting/Techseries.ai_ (branch: main)
Hosting: **Cloudflare Pages** (project `techseries-ai`), deployed **manually with
wrangler**. There are no Cloudflare Pages Functions, no `_redirects`, and no edge
rewrites — clean URLs need a real directory with an index.html.

> **`git push` does NOT publish the site.** It used to, via GitHub Pages. On
> Nov 28, 2026 the `CortazzoConsulting` GitHub account was flagged: the profile
> and every repo return 404 to logged-out visitors and Pages was unpublished,
> while authenticated SSH pushes still work. The site was migrated to Cloudflare
> Pages the same day. Pushing keeps the repo in sync and nothing more — **you
> must run the wrangler deploy below or the change is not live.**

## Files
- `index.html` — the entire website (~9.4MB single-file SPA, base64 images embedded).
  The Oct 22 page carries a 17-image "Event Preview" gallery (the social carousel),
  embedded at 800px wide / JPEG q70 to keep the file from ballooning. Resize any new
  gallery art the same way before embedding — full-resolution art will add megabytes.
  **The file is now ~725KB, not 9.4MB**: most imagery was moved out to real files
  under `media/` and `assets/`. Prefer a real file over a new base64 blob.
- `worker.js` — Cloudflare Worker for email subscriptions via Resend
- `CNAME` — custom domain for Cloudflare Pages
- `og-default.jpg` — 1200x630 site-wide social card (home/all SPA routes)
- `og-aiday.jpg` — 1200x630 social card for Atlanta AI Day
- `og-summit.jpg` — superseded card from the Executive Summit branding
  **Social images must be real files, never base64 data URIs** — LinkedIn, Facebook
  and iMessage cannot fetch a data: URI, so a data-URI og:image shows no preview.
- `atlanta-ai-day/index.html` — static entry point with the event's title, OG/Twitter
  tags and Event schema, handing off to the SPA via /?p=atlanta-ai-day
- `executive-summit/index.html` — kept so old links survive; forwards to /atlanta-ai-day/
- `2027/index.html` — static entry point for the 2027 season, handing off via /?p=2027
- `assets/2027/` — six 960x540 season covers · `assets/aiday/speakers/` — 26 headshots
  (400x400; 24 are live — `aby-varma.jpg` and `stephanie-richards.jpg` are retained
  but unused since Dec 1, 2026) · `assets/partners/` — 8 community-partner logos (PNG)
- `media/` — photo galleries, event video, sponsor logos (`media/logos/`) and the
  two downloadable sponsor decks:
  `media/atlanta-ai-day-sponsorship.pdf` (Dec 10 AI Day, v3, 16pp — linked from
  3 places) and `media/techseries-2027-sponsorship.pdf` (2027 season, v3, 14pp —
  linked from the `#sponsors-2027` CTA row). Neither carries a QR code.
  **The 2027 deck states seat counts (150 / 200 / 950) that were deliberately
  removed from the page copy on Nov 28, 2026** — see the 2027 publication rules.
- `404.html` — branded `noindex` 404. Cloudflare Pages otherwise serves
  `index.html` for unknown paths with a 200, which Google reads as a soft 404
  and is why the site deindexed. Do not remove it.
- `sitemap.xml` — the 3 genuinely distinct URLs (`/`, `/atlanta-ai-day/`,
  `/2027/`). The `?p=` SPA routes are duplicates of `/` and are deliberately
  excluded. · `robots.txt` — allow-all plus the sitemap line. · `.nojekyll`
- `<32-hex>.txt` at the repo root — IndexNow key, lets the site push URL updates
  to Bing/Yandex/Seznam/Naver. Google does not participate; its indexing goes
  through Search Console (the property is `sc-domain:techseries.ai`, verified by
  DNS TXT on the apex).

## Deployment
Two steps, and the second is the one that matters:

```bash
git add index.html && git commit -m "description of change" && git push origin main
```

```bash
export CLOUDFLARE_ACCOUNT_ID=93ffcc7b073cf08b0c105fd75036f2dc
npx --no-install wrangler pages deploy <deploy-dir> --project-name=techseries-ai --branch=main --commit-dirty=true
```

`<deploy-dir>` is a clean copy of the site root: `git archive main | tar -x -C
<dir>`. **`.gitattributes` marks `CLAUDE.md`, `worker.js`, `wrangler.toml` and
`.gitignore` `export-ignore`, which is what keeps them out of that archive.**
On Dec 2, 2026 a deploy built before that existed published CLAUDE.md and
worker.js at the site root — CLAUDE.md carries internal planning figures this
file says must never appear publicly. After any deploy, confirm
`curl -o /dev/null -w '%{http_code}' https://techseries.ai/CLAUDE.md` returns
404. Live in ~40s. Auth is a wrangler OAuth
token for ethan@techseries.ai — re-auth with `npx wrangler login` if it lapses.

Pages and the Worker are two separate deploys from this one repo:
- **Cloudflare Pages** serves the site, from the wrangler command above only.
- **Worker** (`restless-forest-42da`, the email endpoint) deploys via Workers
  Builds, configured by `wrangler.toml`. Once Workers Builds is connected to
  this repo, pushing `worker.js` deploys it too. **That connection runs through
  the flagged GitHub account**, so verify the Worker actually redeployed rather
  than assuming a push did it.

If Workers Builds is ever disconnected, the Worker must be deployed by hand
(dashboard -> Edit code -> paste -> Deploy) and will otherwise silently keep
running old code while the repo moves ahead.

## Event schedule engine — `TS_EVENTS`
Dates live in one array in the script block. The countdown, the "Next Event"
label, the home urgency line, and the completed / "Happening now" badges all read
from it, so **a passing date no longer needs a manual edit**.
- Each dated card carries `data-ts-event="<id>"`; `tsAgeCards()` dims it, flips the
  badge to "✅ Completed" and the arrow to a check once the end time passes, and
  shows a live badge while the event is running.
- The badge selector covers `.tl-tag`, `.pe-badge` and `.tba-badge` — timeline rows
  and series cards use different ones.
- When the last event ends, the countdown reads "2027 season announcing soon".
- Adding an event = one entry in `TS_EVENTS` plus `data-ts-event` on its cards.

## Staged content — `data-ts-reveal`
An element with `data-ts-reveal="<event id>"` and `hidden` stays hidden until that
event's end time passes, then appears on its own. Used for the Oct 22 recap so the page
could ship before the event without publishing it early. The `.pg` page itself also
carries the attribute, and `go()` refuses to open it until the event has ended —
visitors are sent to the live event page instead, so no URL or console call can
surface a page claiming an event already happened.
`pg-past-oct` carries only verifiable facts — speakers, schedule, partners, topics.
The attendance numbers and photo gallery are empty blocks marked
`data-ts-filled="no"` and `hidden`; fill them and flip the flag, so nothing
unverified can render by accident.

## Speaker directory
`pg-speakers` has search + per-event filter chips over the 27 `.spk-full` cards.
Chips are derived from each card's `.spk-ev-tag` at load, so a new speaker shows up
in the filters with no extra wiring — just add the card with its event tag.
Empty groups hide themselves; the count line and empty state update live.

## Social
Instagram: https://www.instagram.com/techseries.ai/ (footer, team links, og:see_also)

## Navigation System
- All pages: `<div id="pg-{id}" class="pg">`
- Navigate with: `go('id')` in JS — `go()` prepends `pg-` to find the element
- Nav map in the script block maps page IDs to nav link IDs
- CRITICAL: every `go('x')` call must have a matching `id="pg-x"` page div
- The desktop nav carries **14 items**. They only fit above ~1220px, so the
  hamburger now covers **≤1219px**, not ≤900px: `@media(min-width:901px) and
  (max-width:1219px)` hides `.nhide` and shows `.ham`. Before that rule the row
  overflowed and clipped "Register →" on iPad landscape and small laptops.
  **Adding a 15th nav item will break the ~1220px fit — re-measure if you do.**
- The mobile menu (`.mob-nav`) carries 15 items and is the full nav; keep it in
  step with `.nlinks` whenever you add a page.

## All 25 Pages
pg-home, pg-2027, pg-series, pg-ev-april, pg-ev-june, pg-ev-august,
pg-ev-october, pg-ev-summit, pg-ev-am, pg-past, pg-past-1,
pg-past-2, pg-past-3, pg-past-4, pg-past-5, pg-past-aug,
pg-speakers, pg-team, pg-sponsors, pg-community, pg-faq,
pg-about, pg-register, pg-past-oct, pg-photos

## Brand
- Fonts: Bebas Neue (display), DM Sans (body), DM Mono (mono)
- Colors: `--blue:#1a3aff` · `--green:#00c472` · `--orange:#ff5a1f` · `--red:#e8192c` · `--gold:#c9a227` · bg `#0a0a0f`
- Nav: TECHSERIES.AI wordmark + "Powered by Getnetworked" (text only, no logo)
- Custom cursor: blue dot + lagging ring, ripple on click
- Mobile hamburger at ≤1219px (was ≤900px; 14 nav items no longer fit)

## Canonical Stats — NEVER CHANGE WITHOUT EXPLICIT INSTRUCTION
(In-person and speaker counts were raised on organizer instruction, Oct 2026. The
2025–2026 Founding Series blocks keep their own historical figures — 300+ attendees
across 3 events, 20+ speakers — and must not be swept up in a global find/replace.)
- Community Members: 500+
- Events This Year: 5
- Industry Speakers: 40+
- Registrations: 1,000+ (2026. Raised from 800+ on organizer instruction,
  Dec 15, 2026, resolving a conflict in that day's brief: its series-total line
  said 800+ while its stat-card list said 1000+. The organizer chose 1000+.)
- In-Person Attendees: 500+ (revised down from 1,000+ on organizer instruction,
  Dec 15, 2026: 221+ across the 3 founding events, plus the 2026 evenings and
  Atlanta AI Day. The old 1,000+ was an inflated figure.)
- Cumulative Event Page Views: 20,000+ (verified GetNetworked total 20,731 across all
  8 events, Dec 15, 2026. AI Day 3,688 · June 3,997 · first three 2,499.)
- Events Completed 2025–2026: 8
- Organic Impressions: 108K+
- Organic Growth: 100%
- Exec Decision-Makers: 237
- Founded: 2025
- Location: Atlanta, Georgia

## 2026 Event Series

| Event | Date | Time | Color | Status |
|-------|------|------|-------|--------|
| AI-Native Companies | Apr 30 | 4:00–7:30 PM | `#6b8cff` | Completed |
| The Economics of AI | Jun 18 | 5:30–7:30 PM | `--green` | Completed |
| Building AI-Ready Teams | Aug 20 | 5:00–7:30 PM | `--orange` | Completed |
| AI in Real Estate: From Leads to Deals | Oct 22 | 5:00–8:30 PM | `--red` | Completed |
| Atlanta AI Day: From AI Pilots to the Agentic Enterprise | Dec 10 | 8:15 AM–4:30 PM | `--gold` | **CURRENT MAIN EVENT** (tickets live) |
| TechSeries AM | Monthly | 7:30–9:00 AM | `#a78bfa` | Recurring |

## Getnetworked URLs
- Community: https://app.getnetworked.com/techseries.ai
- Apr 30: https://app.getnetworked.com/event/-tech-series-kickoff-ai-native-companies-how-modern-businesses-are-actually-running-on-ai
- Jun 18: https://app.getnetworked.com/event/-the-economics-of-ai-roi-costs-and-scaling-reality
- Aug 20: https://app.getnetworked.com/event/-building-ai-ready-teams-talent-culture-leadership-in-the-ai-era
- Oct 22: https://app.getnetworked.com/event/-autonomous-business-systems-from-automation-to-ai-agents
  (The event was renamed in place to AI in Real Estate — the old slug is still the
  live URL and matches the flyer QR code. Don't "fix" it to a real-estate slug.)
- Dec 10: https://app.getnetworked.com/event/atlanta-ai-day
  (The slug was changed on GetNetworked on Oct 22, 2026 — the organizer supplied the
  new link. The old `-executive-summit-the-state-of-ai-in-business-2027` slug is now
  **dead** ("No Events Found"), so any flyer QR code printed against it no longer
  resolves. Every CTA carries `?r=aaahoi`, the host's referral code, which the new
  slug accepts.)

**Referral code rule.** `?r=aaahoi` goes on every *live* GetNetworked CTA — the
Dec 10 event, all six 2027 events and the Founding Pass subscription (all verified
to accept it). It is deliberately **not** on links to finished events (the 2025/26
archive) or the community profile `app.getnetworked.com/techseries.ai`. A supplied
package stripped it site-wide once as a "clean URL" tidy-up; it was restored. If a
future drop removes it, that is a regression, not an improvement.

## Past Events
- **pg-past-1** — Oct 30, 2025 · Responsible AI & Best Practices
  Jeff Sizemore, Mayor Rusty Paul, Kyle Tothill, Vik Dhawan, Ravi Bijlani, Jonathan Hessing
- **pg-past-2** — Dec 18, 2025 · AI in the Workplace
  Amyn Sadruddin, Sarah Woodward, Nandu Shah, Nicola Smith (Southwest Airlines),
  Brian Fletcher, Aby Varma (Spark Novus), Sean Wood, Misha Sulpovar
- **pg-past-3** — Feb 19, 2026 · Future of AI & Business in 2026
  Kwanza Hall, Aby Varma, Erich Starrett, Dr. Beverly Wright, Aylin Orial,
  Mark Michelson, Stephanie Richards, Sree Pradhip & Ameet Shedge
- **pg-past-4** — Apr 30, 2026 · AI-Native Companies (Event 1 of 5)
  49 attended · 92% open to intros · 49% founders
- **pg-past-5** — Jun 18, 2026 · Economics of AI (Event 2 of 5)
  Jonathan Gonzalez (Global Controller, Microsoft)
  3,997 page views · 79 RSVPs · 4 sponsors · YouTube: https://youtu.be/85OhRvhN9jw
- **pg-past-aug** — Aug 20, 2026 · Building AI-Ready Teams (Event 3 of 5)
  James Stovall (Workfast Consulting, ex-Deloitte) + Sara Branch
- **pg-past-oct** — Oct 22, 2026 · AI in Real Estate (Event 4 of 5)
  Revealed automatically by `data-ts-reveal` the moment the event ended, along with
  its card in the `pg-past` grid. Attendance numbers and photos are still the empty
  `data-ts-filled="no"` blocks — fill them and flip the flag when the figures exist.

## Current Main Event — Atlanta AI Day, December 10
The home page was pivoted to Atlanta AI Day on Oct 23, 2026, the morning after the
October event. See the Atlanta AI Day section below for the event itself; what the
pivot changed on the home page:
- The hero's primary button and the hero event card (the flyer card, which is the
  **first thing on mobile**) are both Atlanta AI Day, in `--gold`.
- Those two CTAs are `summit-cta-primary` and `summit-cta-flyer`; they are in
  `summitInit()`'s id list, so `SUMMIT_TICKETS_LIVE` flips their label and href with
  the other four. Never hard-code their text.
- The hero card's ticket row reads "Free RSVP while ticket tiers are finalized",
  which is what GetNetworked actually offers. Don't promise a price there until the
  flag flips.
- The timeline's December row said `DEC 9` while its badge said Dec 10 — fixed.
- The home YouTube block is labelled "Event Film", not "Latest Recap": the film is
  June's and later events now have recaps of their own.

The October page (`pg-ev-october`) is kept as an archive. Its hero badge reads
"✅ Completed", its ticket meta line says the event has ended, and the sidebar CTA
goes to the recap (`pg-past-oct`) with Atlanta AI Day underneath — it no longer
sells tickets to a finished event. The August recap's "next event" button points at
Atlanta AI Day too.

### Previous main event — October 22 (completed)
**Tech Series: AI in Real Estate — From Leads to Deals**
How AI Agents & Automation Are Reshaping Real Estate. Industry-focused edition for
agents, brokers, investors, developers, lenders, property managers, builders,
architects, proptech, and vendors. Curated networking + AI-powered attendee matches
through GetNetworked.
- **Speakers (announced Oct 2026):**
  - Micro keynotes: Glennda Baker (The Queen of Real Estate Video, 1.4M+ followers,
    1B+ views) · Jim Fountain (Founder, Elated Real Estate, 27+ yrs, 1,000+ homeowners,
    $1B+ volume)
  - Panel: Tim Wright (moderator, Cushman & Wakefield) · Jessica Wade (eXp Realty) ·
    Mark Phillips (Phillips Brothers Real Estate) · Tim Stone (Seo Capital Group)
  - Host & MC: Ethan Cortazzo
- Partners: Ohlson & Medlock (closing attorneys), Elated Real Estate,
  Venture CPA & Tax Advisors, Life Time Work Sandy Springs (venue), Getnetworked
- Format: Keynote + Industry Panel + Workflow Demos + Q&A + Networking Reception
- Schedule: 5:00–6:00 arrival, curated networking + partner showcase →
  6:00–7:30 main program → 7:30–8:30 networking reception
- Food: light bites, drinks, charcuterie
- Tickets: **General Admission $30 (current)** · VIP Connect $49 (limited) ·
  Team Pass $75 (4 attendees). Early Bird $20 closed Oct 12 and its tier card was
  removed entirely on Oct 22 — a stale search-index copy was still surfacing the
  expired promo. Nothing on the October page mentions Early Bird now.
- When a price window closes, update: home urgency line, home hero card ticket row,
  series card blurb, event hero meta, the tier cards, the sidebar card rows and
  footnote, and **both** pricing FAQs (there are two).

## Venue
Life Time Work Sandy Springs — 5600 Roswell Rd Building C, Sandy Springs, GA 30342

## Key Contact
Ethan Cortazzo — Founder & CEO, Getnetworked
ethan@techseries.ai · (480) 268-3484 · moderates all events

## Email System
- Worker endpoint: https://restless-forest-42da.ethan-93f.workers.dev/subscribe
- From: ethan@techseries.ai · Notify: ethan@techseries.ai
- techseries.ai is a verified sending domain in Resend. The records live in
  Cloudflare DNS: MX + SPF on `send.techseries.ai`, DKIM at
  `resend._domainkey.techseries.ai`. Leave them DNS-only (grey cloud).
- DMARC is `p=quarantine` with relaxed alignment, which those records satisfy.
  Don't move the sender to a domain that isn't verified — mail will be spam-filed.
- Welcome email fires automatically on subscribe
- `RESEND_API_KEY` **is set and email is working** (verified Oct 21, 2026 — /subscribe,
  /speaker and /sponsor all return real Resend message ids).
- **The Resend API key is a Cloudflare Worker secret named `RESEND_API_KEY`.**
  Never hardcode it in `worker.js` or write it into this file — this repo is public.
  Set or rotate it with: `wrangler secret put RESEND_API_KEY`

## Sponsor Pricing
- Single event: Platinum $2K · Gold $1K · Silver $500 · Bronze $250 · Vendor Booth $500
- 4-event series: Platinum $6,500 · Gold $3,250 · Silver $1,750 · Bronze $900
- Atlanta AI Day (Dec 10, 2026): Presenting $10K · Platinum $5K · Gold $2.5K · Silver $1K
- 2027 season — see the 2027 section below (evenings, AI Day 2027, annual, Flex 3-pack)
- Annual partner: Platinum $10K · Gold $5K · Silver $2.5K · Bronze $1.25K

Sponsor inquiries stay as an internal form emailing ethan@techseries.ai.

## Key CSS Classes
`.pg` page wrapper (display:none unless `.on`) · `.s` section container · `.H2` display heading · `.desc` body paragraph
`.ev-hero`, `.ev-body`, `.ev-grid`, `.ev-main`, `.ev-card` — event page layout
`.pe-card`, `.pe-grid` — past event cards
`.schedule`, `.schedule-row`, `.schedule-time`, `.schedule-body` — event schedules
`.bp` primary blue button · `.bo` outline button · `.lbl` uppercase label
`.stats`, `.stat-item`, `.stat-num` — stats grid · `.pills`, `.pill` — tag pills
`.tli`, `.tl-date`, `.tl-body` — home timeline
`.comm-card`, `.comm-num` — community stats · `.faq-item` — FAQ accordion
`.gallery-img` — clickable photo (triggers lightbox)

## Key JS Functions
`go(id)` navigate to page · `toggleMob()` mobile menu · `toggleFAQ(el)` FAQ accordion
`openLightbox(src, alt, groupId)` · `lightboxNav(dir)` · `closeLightbox(e)`
`submitEmail()` email form submission · `updateHomeCd()` countdown timer · `countUp(el)` stat counter

## Critical Rules
1. NEVER change canonical stats without explicit instruction
2. Every `go('x')` needs a matching `id="pg-x"` — verify after edits
3. Div balance: every `<div>` needs a `</div>` — count after structural changes
4. Images are base64-embedded — never remove or externalize them
5. All event registration links go to Getnetworked URLs
6. Founded 2025 — never say 2024
7. Single file — everything lives in `index.html`
8. Never commit secrets. The Resend key belongs in a Cloudflare secret, not the repo
9. After any page rebuild, verify div balance and test navigation

## How to Update When an Event Completes
1. Add a past event card to the `pg-past` `.pe-grid` (newest first)
2. Create the `pg-past-{id}` detail page
3. Mark the series card Completed
4. Update home timeline: `opacity:.7`, change tag to Completed
5. Mark the next event "Next Up" on the series page
6. Update home hero: new flyer, countdown date, CTA button color + URL
7. Update the urgency line and hero card details
8. Add the new page to the nav map in `go()`
9. Update overall site stats if needed


## Atlanta AI Day — Thursday, December 10, 2026
Year-end flagship: "The State of AI — Now & Next". Tagline: one city, every AI
community, one day. Page: `pg-ev-summit` (id kept; only the branding changed),
reachable at techseries.ai/atlanta-ai-day/ and the legacy /executive-summit/.
- 8:15 AM–4:30 PM · **Life Time Work Sandy Springs — venue is CONFIRMED**, not TBA
- Positioning is now "From AI Pilots to the Agentic Enterprise" (the "State of AI"
  line is retired). 24 speakers, 16 schedule rows, 3 panels. Jeff Sizemore opened
  at 9:10 AM and is listed on the page and in the speaker directory, but by the
  organizer's instruction (Dec 15, 2026) **no recording of him may be published**
  — he is deliberately absent from the 11 session replays.
- Built in blocks with real breaks, not back-to-back sessions
- Tickets: GetNetworked is the only checkout. Pricing lives there, not in the repo.
- **8 community partners are published** and hardcoded in the markup under
  `assets/partners/*.png`. The old `SUMMIT_PARTNERS` JS array is empty and unused —
  adding an entry there publishes nothing. Edit the HTML.
- **5 confirmed sponsors**: KRENexGen, GetNetworked, Founders Legal, Innovien
  Solutions, OVHcloud — rendered as `.ts-logo` tiles on both the event page and
  the sponsors page.
- **`SUMMIT_TICKETS_LIVE` is now `true`** (flipped once tickets were genuinely
  buyable on GetNetworked). Keep it true unless checkout breaks.
- **The `.summit-ticket` tier cards no longer exist.** A later rebuild replaced the
  per-tier grid with a single "🎟 Tickets on GetNetworked" line (`summit-price-home`).
  `summitInit()` still contains the old per-tier loop and a `summit-price-hero`
  branch; both now match nothing and are dead code. Don't trust that function as a
  description of what renders — read the markup.
- Sponsorship: Presenting $10K (1) · Platinum $5K (2) · Gold $2.5K (4) · Silver $1K (6)


### Atlanta AI Day results (Dec 10, 2026)
81 registered ticket holders · 68 checked in (84% on-site rate) · 100+ total in the
room including 24 speakers at 100% turnout, 9 partner brands and team.
11 published session replays + a 4:20 highlight reel; 3,688 event page views.
**100 public event photos** at `assets/aiday-photos/` (long edge 1400px, ~180–300KB),
shot by Transcend Media — full 126 at https://transcendmedia.agency/getnetworked-ai-day/
26 were pulled from public display on organizer instruction (Dec 15, 2026) and live in
`private-photos/`, which `.gitattributes` marks `export-ignore` so they are in the repo
but never deployed: 001, 006, 017, 018, 020, 022, 026, 027, 032, 038, 039, 040, 042,
043, 046, 055, 071, 077, 087, 100, 102, 104, 110, 111, 118, 121.
**A 17-photo lead-in** runs on both `pg-home` and `pg-ev-summit`, in this order — 002,
012, 028, 036, 037, 044, 059, 060, 064, 070, 081, 088, 096, 097, 109, 122, 123 — each
followed by a “See all photos” button calling `go('photos')`. `pg-photos` carries all
100, with no reveal button. (The organizer's list for this lead-in also named 104, but
they had pulled 104 earlier the same day, so it stays private and the lead-in is 17.
An earlier reviewer-ordered featured set — 012, 088, 044, 041, 028, 084, 076, 037, 122,
064, 085, 096, 059, 081, 058, 030, 123 — was superseded by this one.)
**Counts appear in four places — three captions and the AI Day hero button — so
re-derive them from the file list whenever a photo is pulled.**
`openAidLightbox()` walks only tiles that are visible; `.aid-gal-hidden` and
`revealAidPhotos()` are retained but currently unused. Tiles crop 3:2 with
`object-position:center 35%` — most of the photos are portrait and a centred crop
cut off heads.
Gallery copy: heading “Inside Atlanta AI Day 2026”; no “packed room” or “full house”
language in AI Day copy or alt text (older events keep their own historical wording).
The replay cards carry circular speaker headshots (`.aid-rc-avs`).
The `pg-community` stat grid reads: 8 events · 800+ 2026 registrations · 84% check-in
· 24 speakers · 3,611 page views · Feb 25 next event.

## 2027 Season — `pg-2027`
Announced Nov 28, 2026. Reachable at techseries.ai/2027/, `?p=2027`, and from the
nav ("2027 Season" / "2027 Pass"). Three sections in one page:
`#season-2027`, `#pass-2027` (`?p=2027-pass`), `#sponsors-2027` (`?p=2027-sponsors`).

| # | Event | Date | Time |
|---|-------|------|------|
| 01 | AI in Finance, Wealth & Capital Markets | Thu Feb 25, 2027 | 5:30–9:00 PM |
| 02 | AI in Healthcare & Medical Practice Growth | Thu Apr 15, 2027 | 5:30–9:00 PM |
| 03 | AI in Real Estate & Commercial Development | Thu Jun 10, 2027 | 5:30–9:00 PM |
| 04 | AI in Legal, Risk & Professional Services | Thu Aug 19, 2027 | 5:30–9:00 PM |
| 05 | AI in Revenue, Marketing & Autonomous Operations | Thu Oct 21, 2027 | 5:30–9:00 PM |
| 06 | Atlanta AI Day 2027 (flagship) | Thu Dec 9, 2027 | 8:15 AM–4:30 PM |

- Evenings $49–$149 · AI Day 2027 $149–$499 · every event approval-gated.
- **Event 01 moved from Thu Feb 18 to Thu Feb 25, 2027** (Dec 11, 2026): Injury
  Bridge booked Life Time Work Sandy Springs for Feb 18. Verify the GetNetworked
  event listing carries the new date too — the site and GetNetworked are separate.
- **Founding 2027 Pass**: $399/year or $79/month, 50 founding spots, $1,244 VIP
  value across the six events (5 × $149 + $499), saves $845. Checkout is the
  GetNetworked subscription URL — never add a second checkout.
- Sponsorship: evenings $5K/$3K/$1.5K/$750 · AI Day 2027 $10K/$5K/$2.5K/$1K ·
  annual 6-event $28K/$16.5K/$8.5K/$4K · Flex 3-event pack 10% off.
- Covers live at `assets/2027/0{1..6}-*.jpg` (960×540). The Dec 9 cover is the
  og:image for /2027/.
- CSS is one `<style id="y27-css">` block; all classes are `.y27-*`. JS is `go2027()`
  plus the `?p=2027*` deep links. Cards are 3-up desktop / 2-up tablet / 1-up phone.

**2027 publication rules**
1. Every card reads "Speakers TBA". No 2027 speaker may be named until the
   organizer approves that specific announcement.
2. **No capacity or speaker counts in copy.** The seat counts ("150 seats",
   "200 seats", and a season-wide "950 executive seats" chip) were removed on
   Nov 28, 2026 — do not reintroduce them.
3. **The cover artwork still carries counts** that the copy no longer does:
   the five evening covers read "150 VETTED LEADERS" and the Dec 9 cover reads
   "25+ SPEAKERS TBA · 200 VETTED LEADERS", baked into the JPEG footer at ~6px.
   They cannot be edited cleanly in place — the footer sits on photographic
   background and the type is too small to re-typeset without visible artefacts.
   **Fix these by re-exporting from the design source, not by pixel editing.**

## Mobile
Audited at 320px and 375px across all 22 reachable pages: no horizontal overflow,
no text under 10.5px, no tap target under 36px. The rules live in one
`@media(max-width:900px)` block near the topbar styles — it raises the small-label
floor to ~.7rem and gives controls a thumb-sized box. Desktop sizing is untouched.
Note the nav hamburger has its own, wider breakpoint (≤1219px) — see Navigation.
Known deviation: `.ts-logo .tg` sponsor captions render at 8.8px on phones, under
the 10.5px floor. Pre-existing in the Past Sponsors block; the AI Day and 2027
blocks reuse the same component.
**There are two `.mob-nav` rule blocks** (the later one wins). Both must offset by
`var(--tb)` or the dropdown opens underneath the fixed nav.

## Site-wide top banner
`.topbar` is fixed above the nav on every page, promoting Atlanta AI Day. It is
offset-safe: `body{padding-top:var(--tb)}` and `nav{top:var(--tb)}` move together,
so nav-to-content spacing is unchanged. `--tb` is 34px desktop / 32px mobile, where
the `.tb-long` date+venue span is hidden to keep it on one line.

## Intake forms — speaker, sponsor & community partner
`.ev-hero-actions` puts Apply to Speak / Become a Sponsor in the top-right corner of
the Atlanta AI Day hero. They call `jumpToForm(P)`, which scrolls to `{P}-form` and
focuses its first field. Hidden below 1100px, where they would collide with the
title — the Get Involved block right below covers that case.

The **home page** carries the same three options as a `.home-actions` card row, in
the hero's right-hand column directly above the Atlanta AI Day flyer card — the
landing-screen position, no scrolling. Unlike `.ev-hero-actions` it sits in normal
flow rather than absolutely positioned, so it survives on phones: `.hhero-event`
is a flex column and the row takes `order:2` below 900px, which keeps the flyer
first on mobile with the cards straight under it.
- That column is only 420px wide, so a `@media(min-width:901px)` block shrinks the
  cards (`.55rem`, `white-space:nowrap` on the label) to hold each label on one
  line. **Keep that block desktop-scoped** — at phone widths those sizes drop under
  the 10.5px floor the mobile audit enforces.
The cards are a switcher, not links: `showHomeIntake(P)` opens one of the three
home forms (further down, in the Atlanta AI Day block) and hides the other two, so
the page stays short. Speaker is open by default.
- **Gotcha:** the mobile block's catch-all
  `.pg button:not(.bp):not(.bo):not(.ev-back){display:inline-flex;align-items:center}`
  outranks `.home-actions button` and pulls the card's label and `.ha-sub` onto one
  line. `.home-actions button{display:block !important}` inside that same media
  query is what keeps them stacked. The event-page copy never hit this because it
  hides below 1100px.

Real forms, not mailto. `submitIntake(kind, P)` in `index.html` POSTs JSON to the
Worker. `P` is the element-id prefix, so the same form can appear more than once:
`spk` / `spo` / `spar` (speaker, sponsor, community partner on the Atlanta AI Day
page) and `hspk` / `hspo` / `hspar` (the same three on the home page). Every instance
needs its own `{P}-form`, `{P}-first`, `{P}-last`, `{P}-email`, `{P}-btn`,
`{P}-status` — duplicate ids will break both copies. The home copies are generated
from the AI Day originals, so keep the two sets in step when you change a field.

`jumpToForm(P)` scrolls with `window.scrollTo`, not `scrollIntoView`: `.pg` sets
`overflow-y:auto`, so it counts as the form's scrolling ancestor even though it
never scrolls, and `scrollIntoView` stalls against it once the form is more than a
screen away. The offset it subtracts clears the fixed topbar + nav. Note that
smooth scrolling is rAF-driven, so it does not visibly run while the preview pane
is hidden — stub `window.scrollTo` to check the target instead of the animation.
- `POST /speaker` — firstName, lastName, email
- `POST /sponsor` — plus company, interest, message
- `POST /partner` — community partners / AI community builders, same shape as sponsor
The extra fields are only attached for `sponsor` and `partner`; adding a fourth kind
that needs them means updating that condition in `submitIntake` too.
Both send a TechSeries-branded confirmation to the applicant (`intakeEmailHTML`) and a
notification to ethan@techseries.ai with `reply_to` set to the applicant. Submitted
values are HTML-escaped before entering the notification email.
The UI validates first name and email, disables the button while sending, hides the
inputs on success, and on failure shows the server's reason plus a mailto fallback.
**Never replace these with a form that posts nowhere** — the old sponsors-page form
faked a success message while discarding submissions.

### Publication rules for Atlanta AI Day — do not break these
1. **No community partner or speaker may be named, logo'd, or hinted at** anywhere —
   page copy, metadata, structured data, or source — until the organizer approves
   that specific announcement in writing. `SUMMIT_PARTNERS` ships empty and the
   partner block stays `hidden`; adding an entry is what publishes it.
2. Speakers show "Speaker Announcements Coming Soon" until confirmed.
3. No attendance projections. Internal targets (200–300 attendees, 6–8 partners,
   12–18 speakers) are planning figures and must never appear publicly.
4. Venue is confirmed: Life Time Work Sandy Springs. (Was TBA until Oct 2026.)
5. Don't promise catering, VIP perks, or sponsor activations before they're confirmed.
6. Registration/payment stays on GetNetworked — never add a second checkout.
7. Atlanta AI Day changes are deployed normally now; the pre-launch approval gate
   applied to the original summit build.
8. No unverified attendance or speaker counts in copy **or artwork**. The supplied
   summit flyer's "1,000+ attendees · 30+ speakers" line was painted out before use.
9. **Artwork carries QR codes — re-check them whenever a GetNetworked slug changes.**
   When the Dec 10 slug moved to `/event/atlanta-ai-day` (Oct 22, 2026), the AI Day
   hero banner, the series/sidebar flyer and `og-aiday.jpg` were all still encoding
   the dead old URL. The QR in each was regenerated and composited back in; all three
   now decode to the new link. Past-event flyers keep their historical QR codes
   (some point at the retired `app.net-worked.ai` domain) — leave those alone.
   Decode a QR with CoreImage's `CIDetectorTypeQRCode`; `zbarimg`/PIL are not
   installed on this machine, and a flyer embedded at 800px/q70 can blur its QR
   past the point of scanning, so verify after re-encoding.
