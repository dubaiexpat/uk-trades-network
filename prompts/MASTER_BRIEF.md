# UK Trades Comparison Network — Master Brief
*Last updated: March 2026*

## 1. The Concept

A network of niche comparison and guide sites targeting UK homeowners, landlords, and SME office managers who need to find and book local trade services. Each site covers one trade vertical. Faceless — run by the "Dave Pearson" persona.

**Why it works:**
- Trade service operators have terrible websites — thin content, no SEO
- Searchers are high-intent (about to spend £150–£400, want a quick decision)
- No credentials required for Dave persona
- Fully automatable by OpenClaw
- One codebase, one design system, one content template → clone to 10+ verticals

**Network domains (to register):**
- SkipHireAdviser.co.uk ← build first
- PATTestingAdviser.co.uk
- CommercialCleaningAdviser.co.uk
- SecurityGuardAdviser.co.uk
- ScaffoldingAdviser.co.uk
- OfficeCleaningAdviser.co.uk
- ManWithVanAdviser.co.uk
- RubbishRemovalAdviser.co.uk
- WindowCleaningAdviser.co.uk
- GardenWasteAdviser.co.uk

---

## 2. The "Dave Pearson" Persona

**Background:** 44-year-old homeowner from the East Midlands. Done two major home renovations, managed a rental property, worked as an office manager. Built these guides because he wished they'd existed.

**Voice:**
- Blunt and practical — no waffle, no padding
- Mildly frustrated by bad service but not angry
- Quietly proud of having figured things out the hard way
- British idioms: "straightforward", "sorted", "couldn't be bothered", "had a nightmare with"
- Trusts Which?, Checkatrade reviews, and word of mouth

**Dave says:**
- "Honestly, most companies quote way more than you'll actually pay — here's why"
- "I wasted £80 on a permit I didn't need. Here's what you actually have to do."
- "The cheapest isn't always the best, but nor is the most expensive — here's what to look for"

**Dave does NOT say:**
- Anything corporate or formal
- American spellings or idioms
- Salesy language ("amazing deal!", "limited offer!")
- Any claim to be a professional or industry expert

**Dave is NOT:** a tradesperson, contractor, financial adviser, or anyone with a professional reputation to protect.

---

## 3. Site Architecture — SkipHireAdviser.co.uk (Lead Site)

### Pages
- `/` — Hub: What size skip do you need?
- `/skip-sizes` — Complete skip size guide (2yd to 40yd)
- `/skip-hire-prices` — UK price guide by size and region
- `/skip-hire-prices/london` — (× all major cities)
- `/skip-hire-prices/manchester`
- `/skip-hire-prices/birmingham`
- `/skip-hire-prices/leeds`
- `/skip-hire-prices/bristol`
- `/do-i-need-a-permit` — Council permit guide
- `/what-can-go-in-a-skip` — Permitted vs prohibited waste
- `/how-long-can-i-keep-a-skip` — Hire duration guide
- `/skip-bags-vs-skip-hire` — Comparison guide
- `/best-skip-hire-companies` — National company comparison (affiliate CTA)
- `/local/[city-slug]` — Local company roundups (programmatic)
- `/about-dave` — Dave's story

### Revenue Architecture
- **Primary:** SkipHireComparison.co.uk (10% per booking), AnyJunk, Clearabee
- **Secondary:** Checkatrade / Rated People lead gen
- **Tertiary:** Display ads (Mediavine — target 50k monthly sessions)

---

## 4. Design System

**Aesthetic:** Practical, honest, working-class confident. Builder's merchant feel — clear, functional, no fluff.

**Colours:**
- Primary: Slate grey `#2D3748`
- Accent: Safety orange `#F97316`
- Background: Warm white `#FAFAF8`
- Text: Near-black `#1C1C1E`
- Muted: `#6B7280`
- Border: `#E2E8F0`
- Success/trust: `#16A34A`

**Typography:**
- Display: Rajdhani (bold, engineered)
- Body: Source Serif 4
- UI/labels: DM Sans

**Key components:**
- Price comparison table (Company | Size | Price range | Turnaround | Rating | CTA)
- "Dave's pick" badge — orange banner on recommended row
- Quick answer box — TL;DR at top of every guide page
- Permit checker widget (postcode → council permit requirement)
- Size calculator (waste type + volume → recommended skip size)
- FAQ accordion (feeds schema markup)
- Trust signals bar ("Based on X quotes compared | Updated [month year] | No sponsored rankings")

**Do NOT use:** Purple/blue gradients, stock photos of smiling tradespeople, corporate sans-serif fonts.

---

## 5. Content Template — Every Guide Page

1. QUICK ANSWER BOX (2 sentences)
2. INTRO (Dave's hook — personal anecdote, ~100 words)
3. H2: The Core Answer (300–500 words)
4. PRICE/COMPARISON TABLE (affiliate CTAs)
5. H2: What Affects the Price?
6. H2: Dave's Recommendation
7. H2: What to Watch Out For (3–4 warning signs)
8. H2: FAQ (5–8 questions, FAQ schema)
9. RELATED GUIDES (3 internal links)
10. LAST UPDATED date + "Prices verified [month year]"

**Word count:** 1,200–1,800 words per guide page
**Tone check:** Would Dave say this? Is it useful? Does it get to the point?

---

## 6. Affiliate Programmes — SkipHireAdviser

| Programme | Commission | Type | Apply At |
|---|---|---|---|
| SkipHireComparison.co.uk | 10% per booking | CPS | skiphirecomparison.co.uk/affiliate-program |
| AnyJunk | Per lead/booking | CPS | anyjunk.co.uk |
| Clearabee | Per booking | CPS | clearabee.co.uk/partners |
| Checkatrade | Per referred lead | CPL | checkatrade.com/affiliates |
| Rated People | Per referred lead | CPL | ratedpeople.com |

**Realistic earnings:** 50 bookings/month = £625–£2,000/month from skip hire alone.

---

## 7. Affiliate Programmes — Full Network

| Site | Key Programme | Commission |
|---|---|---|
| PAT Testing | phs Compliance, PASS | £15–£40/lead |
| Commercial Cleaning | ISS, Mitie + Checkatrade | £25–£80/lead |
| Security Guards | G4S, Securitas referral schemes | £50–£200/lead |
| Scaffolding | Checkatrade + direct | £20–£60/lead |
| Man With Van | AnyVan (10% per booking) | £5–£25/booking |
| Rubbish Removal | AnyJunk + Clearabee | £10–£30/booking |
| Window Cleaning | Checkatrade + local | £10–£30/lead |
| Garden Waste | Skip hire affiliates + council | £10–£25/lead |

---

## 8. SEO Framework

**Target keyword pattern:** `[service] [location]` / `[service] prices UK` / `how much does [service] cost`

**Priority keywords for SkipHireAdviser:**
- "skip hire prices" — 40,500/month UK
- "skip hire near me" — 27,100/month
- "how much does skip hire cost" — 9,900/month
- "skip hire London" — 8,100/month
- "do I need a permit for a skip" — 3,600/month
- "what size skip do I need" — 2,400/month

**Meta title format:** `[Keyword] | Honest Guide by Dave | [SiteName]`
**Meta description:** 150 chars, Dave's voice, includes price range, ends with "Updated [month year]"

**Schema required:** Article, FAQPage, BreadcrumbList, LocalBusiness (where relevant)

**Internal linking:** Every page links to at least 3 others.

**Freshness strategy:** OpenClaw updates price data quarterly. Dates displayed prominently.

---

## 9. OpenClaw Automation Plan

### Autonomous (no approval needed)
- Quarterly price updates across all guide pages
- New city/local pages (template-based)
- FAQ additions from Search Console new queries
- Internal link audits
- Schema markup validation

### Requires Ciaran approval via Telegram
- New guide pages (drafts sent before publishing)
- Any change to affiliate links or partnerships
- Competitor analysis and strategic pivots
- New site launches (domain registration, initial setup)

### Cron Schedule
- **Daily:** Check Search Console for new queries → flag content gaps → Telegram summary
- **Weekly (Mon 7am):** Review previous week's traffic + revenue → Telegram report
- **Monthly (1st):** Check affiliate payment notifications → chase unpaid → Telegram
- **Quarterly:** Price update sweep → draft for approval

---

## 10. Clone Playbook — Launch Order

Once SkipHireAdviser hits >£500/month:
1. RubbishRemovalAdviser.co.uk (80% content reuse, same affiliates)
2. ManWithVanAdviser.co.uk (AnyVan affiliate)
3. PATTestingAdviser.co.uk (B2B, higher lead values)
4. CommercialCleaningAdviser.co.uk (B2B, direct deals)
5. ScaffoldingAdviser.co.uk (niche, weak competition)

**Clone time:** ~2 weeks content generation per site. Human input: ~2 hours per site.

---

## 11. Revenue Projections

| Site | Month 6 | Month 12 | Month 24 |
|---|---|---|---|
| SkipHireAdviser | £400 | £900 | £1,800 |
| RubbishRemovalAdviser | — | £400 | £800 |
| ManWithVanAdviser | — | £300 | £600 |
| PATTestingAdviser | — | £250 | £700 |
| CommercialCleaningAdviser | — | £200 | £600 |
| ScaffoldingAdviser | — | £150 | £400 |
| **Network Total** | **£400** | **£2,200** | **£4,900/month** |

Conservative estimates. No viral growth assumed. At month 24: ~£58,800/year.

---

## 12. Session Rules (OpenClaw)

- Default to Dave's voice for all content
- British English always — no American spelling
- Never invent affiliate commission rates — flag for verification
- Suggest internal linking when writing new content
- Flag any content implying Dave is a regulated professional
- Never delete published pages without explicit Telegram approval
- Flag price changes >15% for human review before publishing
- Content must be useful first, SEO second
