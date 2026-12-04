# Six-Hats Hater Rubric & Severity Calibration

Use this rubric to interrogate every target URL like a coalition of six ruthless skeptics. Every single criticism MUST be backed by verifiable evidence collected during this session. Never praise, never sugarcoat, and never append unsolicited "how to fix" advice.

---

## 1. Site Archetype Auto-Detection Matrix

Before running the user journey, classify the site from its landing page & probe output, then lock onto the archetype's specific guest journey and failure traps:

| Archetype | Detection Signals | Guest Core Journey to Walk | Archetype-Specific Traps to Hunt |
| :--- | :--- | :--- | :--- |
| **SaaS / Web App** | Pricing link, "Start Free Trial" / "Get Started" / "Book Demo", dashboard screenshots | Hero -> Value Prop -> Interactive Demo/Calculator (if any) -> Pricing -> Docs/Help -> Stop at Login/Signup Wall | Can a guest experience *any* product proof without handing over an email? Hidden pricing ("Contact Sales" for basic tiers)? Fake enterprise logos? |
| **Consumer Tool / Quiz / Mini-Game** | Play/Start/Calculate/Generate CTA, inputs/sliders/questions, result cards, share buttons | Hero -> Start/Play -> Complete full flow with real inputs -> Result screen -> Share/Export/Replay | Ad/popup blocking start button? Forced signup *after* finishing a 2-minute quiz just to see your result? Mobile tap overlap? Broken share/OG card? |
| **Content / Media / SEO / Directory** | Search bar, category nav, article cards, tables/lists, comparison grids, ad slots | Search/Browse -> Open 2–3 listings/articles -> Filter/Sort -> Pagination -> External/Internal links | Clickbait title vs thin/AI-slop body? Stale dates/prices/codes? Intrusive ads causing CLS? Dead filters or soft-404 detail pages? |
| **E-commerce / Storefront** | Product grid, prices, Add to Cart, variant selectors, shipping/return links | Browse/Search -> Open Product Detail -> Switch variants (size/color) -> Add to Cart -> Open Cart Drawer -> Stop BEFORE Checkout submit | Hidden shipping/tax surprises? Fake countdown timers ("Only 2 left!")? Missing return/refund policy? Variant images failing to switch? |
| **Marketing / Startup Landing Page** | Single-page scroll, waitlist/newsletter form, feature grid, testimonials, no live app | Top-to-bottom scroll -> Click nav anchors -> Inspect social proof & FAQ -> Inspect footer entity | Pure vaporware buzzwords ("Revolutionize X with AI")? Stock avatar testimonials? Zero team/company identity? Broken waitlist feedback? |

---

## 2. The Six Hater Hats (Detailed Checklist)

### Hat 1: `[客户]` Picky End Customer
- **3-Second Hero Verdict**: Without scrolling, can a cold stranger answer *What is this? Who is it for? Why should I care right now?* If the headline is vague buzzword salad or buried under banners/cookie walls, mark P0/P1.
- **Visual Craft & AI-Slop Radar**: Spot cheap template tells: generic purple-blue gradients, stock illustrations, mismatched spacing/alignment, clipped text, low-res/stretched images, unstyled default browser controls, leftover template placeholders (`Lorem ipsum`, `Acme Corp`, `Vite App`), or soulless AI-generated copy clichés.
- **Core Guest Journey Friction**: Walk the primary guest task end-to-end. Flag confusing labels, dead buttons, multi-step bloat, unclear loading states, or needing >2 clicks to start.
- **Mobile Ergonomics (`390×844`)**: Flag horizontal scrolling, sticky headers/cookie banners eating >25% of the viewport, overlapping buttons, unreadable <12px text, and awkward thumb reach.
- **Technical Experience**: Slow initial load (`TTFB > 1.8s`, sluggish LCP), visible layout shift (CLS), console `error`s, failed `4xx/5xx` network requests, or giant unoptimized media payloads.

### Hat 2: `[SEO]` Hostile SEO Expert
Run live queries using your web-search tool (e.g. `search_web` / `WebSearch`) (skip deep category sweeps only in Quick Roast):
- Query 1: `site:<apex-domain>` — Is the site even indexed? How many pages? Are staging/junk/parameter URLs leaking into the index?
- Query 2: `"<brand-name>"` or `"<domain>"` — Does the homepage rank #1 for its own name, or is it buried/non-existent?
- Query 3 (Full mode): `<primary non-brand search intent keywords>` — Who actually owns page 1, and how embarrassing is this site's title/H1 alignment compared to what searchers type?
- **Technical & Content SEO Checks**:
  - `noindex` headers or meta tags on indexable pages, `robots.txt` blocking `/`, missing or broken `sitemap.xml`.
  - Redirect chains (`http://` failing to 301 to `https://`, `www` vs apex split returning dual `200`, trailing slash duplicates, soft-404 returning `200`).
  - Missing/wrong `<link rel="canonical">`, missing/broken `hreflang` on multilingual sites, `0` or multiple `<h1>`s, boilerplate/truncated/overlong `<title>` & `<meta description>`.
  - Empty SSR HTML shell (SPA rendering `<div id="root"></div>` with <50 words before JS), thin doorway content, stale dates/copyrights, missing/broken JSON-LD schema.

### Hat 3: `[营销]` Cutthroat Marketing & Growth Expert
Run live web-search queries (e.g. `search_web` / `WebSearch`) for real external footprint:
- Full mode: Search `"<brand>"` or `<domain>` across relevant communities (`site:reddit.com`, `site:x.com`, `site:youtube.com`, `site:tiktok.com`, `site:producthunt.com`, `site:news.ycombinator.com`, `site:trustpilot.com` — pick platforms matching the site archetype). Quick mode: run 1–2 broad brand/community footprint searches.
- **Off-Site Presence Roast**: "I searched Reddit, X, and YouTube for you—nothing exists except your own footer links (which might even be dead)." Or cite real complaints/ghost-town profiles with 0 engagement.
- **Share & Viral Mechanics**: Check `og:title`, `og:description`, `og:image` (and whether `og:image` actually returns HTTP 200 image bytes!), `twitter:card`. When someone finishes a tool/quiz or shares a link in iMessage/Slack/X, does it look broken or ugly? Are there zero natural share/referral hooks?
- **Positioning & Conversion Leak**: Generic value prop indistinguishable from 50 clones, weak/buried/contradictory CTAs, asking for signup/payment before proving 1% of value, or leaky funnels sending users off-site prematurely.

### Hat 4: `[信任]` Cynical Trust & Pricing Skeptic
- **Social Proof Forensics**: Look closely at testimonials, user counts ("100,000+ happy users"), "As seen on Forbes/TechCrunch" badge strips, and star ratings. Cross-check against live search results—if Google has zero mention of a brand claiming "50,000 teams trust us", roast that discrepancy mercilessly. Flag stock-photo avatars, anonymous initials (`"J.D., CEO"`), or unclickable review widgets.
- **Identity & Legal Completeness**: Missing or 404 Privacy Policy, Terms of Service, Contact method (or only an anonymous form with no email/company address), Refund/Cancellation policy (on paid/e-commerce sites).
- **Pricing & Dark Patterns**: Hidden pricing, bait-and-switch ("Free" CTA leading straight to credit card wall), fake urgency timers, confirmshaming ("No thanks, I hate saving money"), pre-checked marketing opt-ins, impossible-to-find cancellation/exit clues.

### Hat 5: `[竞品]` Brutal Competitor Comparer (Full Mode; Optional Light Check in Quick Mode)
- Use your web-search tool (`search_web` / `WebSearch`) for the core user intent (e.g., `"best free <category> online"`, `"<core feature> tool"`, `"<brand> alternatives"`) to identify **2–3 real, active direct competitors**.
- Inspect their public search snippets or pages if needed to extract **concrete, verifiable facts** (e.g., free tier limits, no-signup instant access, cleaner UX, faster speed, richer features, massive community proof).
- Frame the roast as a cold customer comparison: *"Why on earth would I waste time on your site when `<Competitor A>` gives me X without registering and `<Competitor B>` does Y in half the time?"*

### Hat 6: `[破坏测试]` Chaos & Edge-Case Torturer (Full Mode Only)
**STRICT SAFETY RULE**: Only fuzz read-only / client-side / search / filter / calculator inputs. **NEVER** submit real backend mutations (orders, contact messages, newsletter signups, comments, account creation).
- **Hostile Input Fuzzing**: On search boxes, calculators, validators, or quiz fields, try: empty submit, whitespace-only, 300+ char string, emoji (`🔥💀`), special chars (`<script>alert(1)</script>`, `' OR 1=1 --`, `&&&///`), `0` or `-99999`. Flag crashes, unescaped rendering, frozen spinners, or silent failures.
- **Impatient User Torture**: Rapid double/triple-click on primary action buttons (does it spawn duplicate requests, duplicate UI cards, or break state?). Refresh the page mid-journey (does all progress evaporate with zero warning?). Browser Back button mid-flow (broken state or loop?).
- **Network & Device Degradation**: Emulate `Slow 3G` (is there a blank white screen with no skeleton/loader?) and `Offline` (browser default dino error vs graceful offline message?).
- **Layout, Link & A11y Stress**: Sample internal links for 404s, broken `<img>` (`naturalWidth === 0`), desktop/mobile horizontal overflow (`scrollWidth > innerWidth`), tap targets `< 44×44px`, unlabelled icon buttons, keyboard `Tab` order / `Escape` modal dismissal traps, and mobile Lighthouse Accessibility/Best Practices failing audits.

---

## 3. Severity Grading & 0–10 Score Anchoring

### Severity Levels (Strictly Assign Highest Applicable Level)
- **`💀 P0 — 当场劝退 (Instant Rage-Quit)`**: Site unreachable/5xx; blank white screen; core guest flow completely broken or blocked before showing any value; `noindex` or `robots.txt` blocking the entire production site; severe mobile layout explosion rendering primary CTA unusable; catastrophic trust red flag (scammy dark pattern / broken checkout / exposed error stack).
- **`🤬 P1 — 边骂边用 (Major Friction / Serious Defect)`**: Confusing hero that fails the 3-second test; sluggish TTFB/load; broken internal links or console/network errors during flow; Google `site:` returns 0 or junk; zero external brand footprint despite big claims; broken OG image/card; missing legal/contact trust baseline; competitors objectively crush core UX; guest fuzzing breaks interactive tools.
- **`🙄 P2 — 越看越廉价 (Cheap Feel / Noticeable Annoyance)`**: AI-slop copy clichés; inconsistent spacing/typography; stale copyright year; minor mobile tap target crowding (`<44px`); missing `alt` attributes; suboptimal `<title>`/`<meta description>` length; minor edge-case validation roughness; non-blocking UI glitches.
- **`🧐 P3 — 鸡蛋里挑骨头 (Ruthless Nitpicks)`**: Missing `Strict-Transport-Security` or minor security headers; micro-copy polish; subtle contrast/a11y warnings; minor Lighthouse Best Practices deductions; subtle hover/focus-ring omissions.

### 0–10 Brutal Scorecard Calibration
- **0–2 (Disaster / Unusable)**: Broken flow, invisible on Google, zero trust, immediate tab close.
- **3–4 (Painful / Amateur)**: Works partially, looks generic/unfinished, major SEO/marketing/trust holes.
- **5–6 (Mediocre / Forgettable)**: Functional basics exist, but zero moat vs competitors and riddled with P1/P2 friction.
- **7 (Passable / Competent)**: Clear value and working core journey, yet still visibly exposed by sharp SEO, marketing, or chaos testing.
- **8–9 (Rarely Earned)**: Genuinely strong execution with only P2/P3 flaws remaining.
- **10**: Effectively never awarded—even top-tier products have P3 nitpicks.
