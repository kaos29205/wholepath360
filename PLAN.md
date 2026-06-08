# Plan: LowerRichlandLove.org — UI/UX Redesign + Automated Events Feed

## Context

lowerrichlandlove.org is a community website for Lower Richland, SC. Current state:
- **Expired SSL certificate** (site shows security warning to all visitors — critical issue)
- No admin access yet (need to obtain credentials or rebuild on a new platform)
- No modern responsive design
- No automated events feed

We're building two things in parallel:
1. **Beautiful UI/UX redesign** — modern, warm, community-focused website
2. **Automated event aggregation** — Trigger.dev task that pulls events from official
   Richland County / Columbia SC sources and auto-posts them to the site daily

---

## Part 1 — UI/UX Redesign

### Recommended Platform: WordPress (self-hosted)

Why WordPress:
- Free Events Calendar plugin with full REST API (auto-posting works)
- Full design control with block-based themes
- Easy for non-technical editors to manage content
- Host on Hostinger or SiteGround (~$3–5/month, includes free SSL via Let's Encrypt)

### Design Direction

**Brand feel:** Warm, community-rooted, Southern pride. Clean and modern — not corporate.

**Color palette:**
- Primary: Deep forest green `#2D5016` (Lower Richland's rural landscape)
- Accent: Warm gold `#E8A838` (warmth, community)
- Background: Off-white `#F9F7F2`
- Text: Near-black `#1A1A1A`

**Typography:**
- Headings: Playfair Display (elegant, Southern warmth)
- Body: Inter or Lato (clean, readable)

**Layout:** Full-width hero sections, card-based event grid, generous whitespace

---

### Site Structure (7 pages)

| Page | Purpose |
|---|---|
| **Home** | Hero + mission statement + upcoming events preview + news highlights |
| **About** | Who we are, mission, history, leadership team |
| **Events** | Full events calendar (auto-populated from Trigger.dev) |
| **Community Resources** | Local services, contacts, helpful links for residents |
| **News & Updates** | Blog posts / announcements |
| **Get Involved** | Volunteer, donate, partner |
| **Contact** | Contact form + map |

### Homepage Sections (top to bottom)

1. **Hero** — Full-width image of Lower Richland community, headline, "See Upcoming Events" CTA button
2. **Mission Banner** — 3-column icon grid: "Connect · Serve · Uplift"
3. **Upcoming Events** — 3-card grid, auto-populated, "View All Events" link
4. **Latest News** — 2-column latest blog posts
5. **Community Stats** — Simple numbers: residents served, events hosted, volunteers
6. **Get Involved CTA** — Full-width warm background section with email signup + volunteer button
7. **Footer** — Nav links, social icons, address, copyright

---

### WordPress Theme + Plugins

| Component | Recommendation |
|---|---|
| Theme | Blocksy (free, fast, full block editor support) |
| Events | The Events Calendar (free tier — has REST API) |
| Forms | WPForms Lite (contact + volunteer forms) |
| SEO | Yoast SEO (free) |
| Performance | WP Super Cache or Cloudflare free CDN |
| SSL | Let's Encrypt via hosting panel (free, auto-renew) |

---

## Part 2 — Automated Events Feed

### Architecture

```
[Daily Trigger.dev Cron — 7am]
        |
        ├── Fetch Richland County RSS
        │   https://www.richlandcountysc.gov/Home/ctl/rss/mid/518
        |
        ├── Scrape City of Columbia Calendar
        │   https://columbiasc.gov/calendar/
        |
        ├── Scrape Richland County Recreation Events
        │   https://richlandcountyrecreation.com/events/
        |
        ├── Scrape The Columbia Star Events
        │   https://www.thecolumbiastar.com/articles/calendar-of-events-325/
        |
        ├── [Gemini Flash] Filter & summarize:
        │   - Is this event relevant to Lower Richland / Columbia community?
        │   - Extract: title, date, time, location, description, category
        │   - Generate a 2-sentence community-friendly summary
        |
        └── [WordPress REST API] POST to /wp-json/tribe/events/v1/events
            - Creates event in The Events Calendar
            - Uses idempotencyKey (event title + date) to prevent duplicates
            - Sets category based on Gemini classification
```

### Trigger.dev Task File

```
src/trigger/events-aggregator/
  fetch-events.ts      ← cron trigger, fetches all 4 sources in parallel
  process-events.ts    ← Gemini filtering + WP REST API posting
```

### Gemini CLI Role

Use `gemini -p` (Gemini Flash) for:
- Relevance filtering: "Is this event relevant to Lower Richland/Columbia SC community residents?"
- Field extraction from unstructured HTML scrapes
- Generating a warm, community-friendly 2-sentence description for each event
- Category tagging: Community / Recreation / Government / Education / Faith / Arts

### Cron Schedule

```
"0 7 * * *"   ← Every day at 7am
```

Lookback window: 25 hours to avoid missing events posted near midnight.

### WordPress REST API Auth

The Events Calendar REST API endpoint:
```
POST https://lowerrichlandlove.org/wp-json/tribe/events/v1/events
Authorization: Basic base64(username:application_password)
```

WordPress Application Passwords (built-in since WP 5.6) — no plugin needed.

### Env Vars Required

```
WP_SITE_URL=https://lowerrichlandlove.org
WP_USERNAME=admin_username
WP_APP_PASSWORD=xxxx xxxx xxxx xxxx xxxx xxxx
GEMINI_API_KEY=...
```

---

## Implementation Phases

### Phase 0 — Prerequisites (user actions needed)
- [ ] Get admin access to lowerrichlandlove.org OR set up new WordPress hosting
- [ ] Fix SSL certificate (if keeping existing host: install Let's Encrypt)
- [ ] Get Gemini API key (free at aistudio.google.com)

### Phase 1 — WordPress Setup & Design
1. Install Blocksy theme + configure brand colors + typography
2. Install The Events Calendar plugin
3. Build all 7 pages with block editor
4. Configure navigation, footer, SSL

### Phase 2 — Trigger.dev Automation
1. Create `src/trigger/events-aggregator/fetch-events.ts`
2. Create `src/trigger/events-aggregator/process-events.ts`
3. Add all env vars to `.env` and Trigger.dev dashboard
4. Test locally: fire a test run, verify events appear in WP dashboard
5. Deploy to production

### Phase 3 — Connect & Verify
1. Confirm daily cron fires and events appear on Events page
2. Test deduplication (run twice on same day — no duplicate events)
3. Mobile test the full site
4. Submit sitemap to Google Search Console

---

## Verification Checklist

- [ ] SSL padlock shows on all pages (no security warnings)
- [ ] Site loads under 3 seconds on mobile
- [ ] Events page shows community events populated by automation
- [ ] Running Trigger.dev task twice doesn't create duplicate events
- [ ] Contact form sends email
- [ ] Site looks good on iPhone and Android

---

## Open Questions

- [ ] Does the user want to keep the existing domain registrar, or transfer it?
- [ ] Who will be the ongoing site editor (to receive WordPress training)?
- [ ] Should the Trigger.dev automation also post a weekly digest to a Facebook page?
