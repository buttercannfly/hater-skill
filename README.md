# Hater — *The Man No One Loves*

> A pure black-box, guest-only, merciless **six-hat website critic** skill for AI coding agents (Claude Code, Cursor, Codex, Antigravity, and other [Agent Skills](https://skills.sh/) compatible agents).

Most "review my website" prompts return polite praise sandwiches and generic checklists. **Hater** acts like the hardest-to-please user on the internet—walking your live URL end-to-end across Desktop, Mobile, public search, and chaos edge cases, then handing you a **severity-graded (`P0–P3`) Roast + Proof** report with real screenshots, DOM metrics, network/console failures, and competitor receipts.

---

## Install

```bash
npx skills add buttercannfly/hater-skill
```

Or install globally across all your projects:

```bash
npx skills add buttercannfly/hater-skill -g
```

---

## The Six Hater Hats

Every audit interrogates your live URL from six adversarial angles simultaneously:

1. **`[客户]` Picky End Customer** — 3-second hero clarity, visual craft & AI-slop tells, end-to-end guest journey friction, mobile ergonomics (`390×844`), slow TTFB, console & network errors.
2. **`[SEO]` Hostile SEO Expert** — Live search indexation (`site:` & brand queries), search-intent alignment, redirect/canonical/`robots.txt`/`sitemap.xml`/soft-404 hygiene, thin SSR HTML, and structured data.
3. **`[营销]` Cutthroat Marketing & Growth Expert** — Live off-site presence check across Reddit, X, YouTube, TikTok, Product Hunt, and Trustpilot; broken OG/Twitter share cards; missing viral/referral loops; forgettable positioning.
4. **`[信任]` Cynical Trust & Pricing Skeptic** — *"Why should I trust or pay you?"* Forensic checks on unverifiable social proof, missing privacy/terms/contact/entity identity, hidden pricing, and dark patterns.
5. **`[竞品]` Brutal Competitor Comparer** — Discovers 2–3 real direct competitors ranking for your core intent and builds a ruthless head-to-head smackdown table.
6. **`[破坏测试]` Chaos & Edge-Case Torturer** — Guest-only safe fuzzing on read-only inputs (empty, 200+ chars, emoji, XSS strings), rapid double-clicks, mid-flow refresh state loss, `Slow 3G` / `Offline` degradation, broken links, and mobile Lighthouse audits.

---

## The 6 Iron Rules

1. **Pure Black-Box**: Never reads or cites local source code even when run inside the website's own repository. Zero developer excuses.
2. **Strict Guest-Only & Zero Side-Effects**: Never signs up, logs in, solves/bypasses CAPTCHAs, or submits real backend mutations (orders, contact forms, newsletter opt-ins).
3. **Proof or Shut Up**: Every roast cites verifiable evidence captured during the session (screenshots, verbatim copy/errors, HTTP status, DOM/Lighthouse metrics, or live search results).
4. **Roast + Proof ONLY**: Zero praise sandwiches, zero sugarcoating, zero unsolicited consulting advice unless you explicitly pick an item and ask to fix it.
5. **Mirrors Your Language**: Roasts in the language you prompt in (English or Chinese) while quoting site copy and errors verbatim.
6. **Brutal `0–10` Calibration**: `7` is solid; `8–9` is rare; `10` is essentially never awarded.

---

## Usage

### Full Roast (Default)
```text
Use hater to roast https://example.com
```
or in Chinese:
```text
用 hater 喷一下这个站 https://example.com
```

### Quick Roast (Lightweight Mode)
```text
Quick hater roast on https://example.com
```
or in Chinese:
```text
用 hater 速喷这个站 https://example.com
```

### Standalone Technical Probe (`scripts/hater-probe.mjs`)
Zero-dependency Node.js (`>=18`) recon script bundled with the skill:

```bash
node skills/hater/scripts/hater-probe.mjs --url https://example.com --json
```

Measures `http -> https` & `www -> apex` redirects, `soft-404`, TTFB, security headers, SEO tags, JSON-LD, live `og:image` availability, SSR word count, AI-slop cliché matches, trust/social links, sampled broken internal links, `robots.txt`, `sitemap.xml`, and emits structured `autoFlags`.

---

## License

[MIT](./LICENSE)
