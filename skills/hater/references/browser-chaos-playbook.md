# Browser & Chaos Testing Playbook (`chrome-devtools` MCP & Portable Fallbacks)

Follow this exact operational sequence to capture real browser telemetry and screenshot evidence without touching local source files or causing backend side effects.

---

## 0. Evidence Storage & Safety Rules

- **Evidence Directory**:
  - If your host agent provides a dedicated artifact directory (e.g., `<artifactDir>`), save every screenshot PNG into `<artifactDir>/hater-evidence/<domain-slug>/` and embed with absolute paths.
  - Otherwise (standard workspace mode), save PNGs into `./hater-reports/<domain-slug>/evidence/` and embed with relative `./evidence/<name>.png` paths from `./hater-reports/<domain-slug>/report.md`.
- **Zero Backend Side-Effects**: Before clicking any submit button, verify from the accessibility snapshot whether it triggers a read-only/client-side action (search, filter, calculator, quiz step, modal toggle) or a write/auth action (login, signup, contact form, newsletter subscribe, checkout, public post). **NEVER submit write/auth forms.** Stop right before them, screenshot the form/wall, and evaluate its UX/friction as a guest.
- **No CAPTCHA Bypass**: If blocked by Cloudflare Turnstile, reCAPTCHA, or anti-bot challenge, stop immediately, screenshot the block, and report it honestly.

---

## 1. Phase A — Desktop Audit (`1440×900`)

1. **Open Clean Tab**:
   - Call `new_page({ url: "<target-url>" })` (or `navigate_page` if reusing an owned tab, then `resize_page({ pageId, width: 1440, height: 900 })`).
   - Wait briefly (`wait_for` if needed for dynamic content to settle, without wasting long waits—if it stays blank after reasonable load, that *is* a P0/P1 finding).
2. **Capture Hero Screenshot (3-Second Test)**:
   - `take_screenshot({ pageId, filePath: "<evidenceDir>/01-desktop-hero.png" })`
3. **Harvest Console & Network Evidence**:
   - `list_console_messages({ pageId, types: ["error", "warn", "issue"], includePreservedMessages: true })`
   - `list_network_requests({ pageId, includePreservedRequests: true })` — inspect for `>=400` responses, failed requests, blocked CORS, or bloated assets.
4. **Run Desktop DOM Health & Ergonomics Audit (`evaluate_script`)**:
   Run this single read-only script to collect exact DOM metrics:
   ```js
   () => {
     const doc = document.documentElement;
     const bodyText = (document.body?.innerText || '').trim();
     const imgs = [...document.querySelectorAll('img')];
     const brokenImgs = imgs
       .filter((i) => i.complete && i.naturalWidth === 0)
       .map((i) => i.getAttribute('src') || '(no src)');
     const missingAlt = imgs.filter((i) => !i.hasAttribute('alt') || i.getAttribute('alt').trim() === '').length;

     const interactive = [...document.querySelectorAll('a, button, input, select, textarea, [role="button"]')];
     const tinyTargets = [];
     const unlabelled = [];
     for (const el of interactive) {
       const r = el.getBoundingClientRect();
       const style = getComputedStyle(el);
       if (r.width === 0 || r.height === 0 || style.visibility === 'hidden' || style.display === 'none') continue;
       if (r.width < 44 || r.height < 44) {
         tinyTargets.push({
           tag: el.tagName.toLowerCase(),
           text: (el.innerText || el.getAttribute('aria-label') || '').trim().slice(0, 40),
           w: Math.round(r.width),
           h: Math.round(r.height),
         });
       }
       const label = (el.innerText || el.getAttribute('aria-label') || el.getAttribute('title') || el.getAttribute('placeholder') || '').trim();
       if (!label && el.tagName !== 'INPUT') {
         unlabelled.push({ tag: el.tagName.toLowerCase(), cls: String(el.className || '').slice(0, 40) });
       }
     }

     const h1 = document.querySelector('h1');
     const nav = document.querySelector('header, nav');
     return {
       finalUrl: location.href,
       title: document.title,
       viewport: { innerWidth: window.innerWidth, innerHeight: window.innerHeight, scrollWidth: doc.scrollWidth, scrollHeight: doc.scrollHeight },
       horizontalOverflowPx: Math.max(0, doc.scrollWidth - window.innerWidth),
       visibleWordCount: bodyText.split(/\s+/).filter(Boolean).length,
       h1Text: h1 ? h1.innerText.trim().slice(0, 120) : null,
       h1Rect: h1 ? h1.getBoundingClientRect() : null,
       headerHeight: nav ? Math.round(nav.getBoundingClientRect().height) : 0,
       imgTotal: imgs.length,
       brokenImgs: brokenImgs.slice(0, 10),
       missingAlt,
       tinyTargetsCount: tinyTargets.length,
       tinyTargetsSample: tinyTargets.slice(0, 8),
       unlabelledInteractiveCount: unlabelled.length,
       unlabelledSample: unlabelled.slice(0, 6),
     };
   }
   ```
5. **Walk the Core Guest Journey**:
   - Call `take_snapshot({ pageId })` to inspect structure and interactive `uid`s.
   - Click primary CTA / navigation / tool inputs using `click` and `fill` according to the detected Site Archetype.
   - Capture screenshots of friction, ugly states, dead-ends, or forced login/paywalls (`02-desktop-journey-1.png`, `02-desktop-journey-2.png`, etc.).
   - In **Full mode**, also scroll to footer and inspect pricing, legal links, and testimonials (`02-desktop-trust-footer.png`).

---

## 2. Phase B — Mobile Audit (`390×844` Touch)

1. **Emulate Mobile Viewport**:
   - `emulate({ pageId, viewport: "390x844x3,mobile,touch" })`
   - `navigate_page({ pageId, type: "reload" })` (or navigate back to target landing URL).
2. **Capture Mobile Hero**:
   - `take_screenshot({ pageId, filePath: "<evidenceDir>/03-mobile-hero.png" })`
3. **Re-run Mobile DOM Audit (`evaluate_script`)**:
   - Check `horizontalOverflowPx > 0`, `tinyTargetsCount`, header/cookie banner height vs `844px`, and whether the primary CTA sits above the fold (`bottom <= 844`).
4. **Test Mobile Navigation & Core Step**:
   - Open mobile hamburger menu (if present) and test at least one core interaction on mobile. Screenshot any clipping, overlapping buttons, or horizontal scroll (`04-mobile-defect-*.png`).
5. **Reset Emulation Before Chaos/Desktop Checks if Needed**:
   - Call `emulate({ pageId })` to clear mobile/network overrides cleanly.

---

## 3. Phase C — Chaos, Network & Lighthouse Torture (Full Mode Only)

Skip this phase if running **Quick Roast**.

1. **Guest Input Fuzzing (Read-Only Controls Only)**:
   - On search bars, filters, calculators, or quiz fields: test empty submit, a 200+ char gibberish string, emoji (`🔥💀`), and special characters (`<script>alert(1)</script>` or `' OR 1=1 --`). Screenshot any crash, broken layout, or missing validation (`05-chaos-input.png`).
2. **Impatient User Torture**:
   - Rapid double-click a safe interactive button (`click` twice quickly) or hit browser reload (`navigate_page({ pageId, type: "reload" })`) mid-flow to verify whether progress/state disappears silently.
3. **Network Torture**:
   - `emulate({ pageId, networkConditions: "Slow 3G" })` -> reload target URL -> observe loading behavior / blank screen -> screenshot if egregious (`06-chaos-slow3g.png`).
   - Optionally test `emulate({ pageId, networkConditions: "Offline" })` on an interactive app/tool to see how it handles lost connection.
   - **Always reset**: `emulate({ pageId })`.
4. **Lighthouse Audit**:
   - `lighthouse_audit({ pageId, device: "mobile", mode: "navigation" })`
   - Extract real scores (`accessibility`, `seo`, `best-practices`) and exact failing audit titles/DOM selectors as indisputable `[破坏测试]` & `[SEO]` proof.
5. **Clean Up**:
   - Call `close_page({ pageId })` when done (avoid leaving clutter tabs open).

---

## 4. Fallback When `chrome-devtools` MCP Is Unavailable

If `chrome-devtools` MCP is not installed or fails to connect:
1. Fall back to whichever browser automation tool your environment provides (e.g., Playwright MCP, a dedicated `browser` subagent, or headless Playwright if already installed locally) using the exact same **Guest-Only, Zero Side-Effects** rules and saving screenshots into `<evidenceDir>/`.
2. If neither `chrome-devtools` nor a fallback browser tool can capture Lighthouse/console telemetry, state the exact gap transparently in the Raw Audit Appendix—**never invent console errors, Lighthouse scores, or DOM numbers**.
