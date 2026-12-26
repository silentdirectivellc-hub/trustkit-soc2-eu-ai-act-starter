# WCAG 2.2 Level AA Accessibility Conformance Checklist

> **Independent Operational Readiness Notice (16 CFR § 461.2):** This template is an independent
> operational documentation starter published by Silent Directive LLC. Silent Directive LLC is
> **not** a law firm, CPA firm, AICPA-accredited audit firm, or government/regulatory agency.
> Nothing in this document constitutes legal advice, tax advice, or official SOC 2, EU AI Act,
> WCAG 2.2, or HIPAA certification. Have qualified legal counsel and an independent auditor review
> your completed policies before relying on them in customer contracts or regulatory filings.


## Document Control

| Field | Value |
| :--- | :--- |
| Document ID | TK-WCAG-01 |
| Version | 1.0 |
| Framework Alignment | W3C WCAG 2.2 Level AA (ADA Title III / EU Accessibility Act / EN 301 549 readiness prep) |
| Checklist Owner | `[Frontend Engineering / Design Lead]` |
| Audit Cadence | Every major UI release & Semi-Annual full manual audit |
| Effective Date | `[YYYY-MM-DD]` |

## 1. Non-Negotiable Engineering Rule: Zero Broken JavaScript Accessibility Overlays

`[Company Name]` **strictly prohibits** third-party JavaScript accessibility overlay widgets, "one-line ADA compliance toolbars," or AI-injected DOM patch scripts as a substitute for native accessibility remediation.
- Overlays do not fix underlying semantic HTML, keyboard focus traps, broken ARIA state machines, or form validation failures.
- Overlays frequently conflict with users' native assistive technologies (NVDA, JAWS, VoiceOver, ZoomText) and have been repeatedly criticized in accessibility litigation and regulatory enforcement actions.
- All conformance work is implemented directly in first-party HTML, CSS, and JavaScript components and verified through both automated CI rules and manual assistive-technology testing.

## 2. Core WCAG 2.1 + 2.2 Level AA Engineering Checklist

### A. Perceivable
- [ ] **1.1.1 Non-text Content (A):** Meaningful images carry concise `alt` text; purely decorative icons/SVGs use `aria-hidden="true"` or `alt=""`.
- [ ] **1.3.1 Info & Relationships (A):** Proper landmark regions (`<header>`, `<nav>`, `<main>`, `<footer>`), single logical `<h1>`, sequential headings (`h1` -> `h2` -> `h3`), and `<label for="...">` bound to every input.
- [ ] **1.4.1 Use of Color (A):** Status, errors, and chart series never rely on color alone (pair with text label, pattern, or icon).
- [ ] **1.4.3 Contrast Minimum (AA):** Normal text >= **4.5:1** contrast ratio; large text (>= 24px regular or >= 18.66px bold) >= **3.0:1**.
- [ ] **1.4.4 Resize Text & 1.4.10 Reflow (AA):** Page remains readable and functional at 200% zoom and 320px CSS viewport width with zero horizontal scrolling on primary content.
- [ ] **1.4.11 Non-text Contrast (AA):** Form borders, focus indicators, buttons, and chart bars achieve >= **3.0:1** contrast against adjacent colors.

### B. Operable (Including Key WCAG 2.2 AA Additions)
- [ ] **2.1.1 Keyboard & 2.1.2 No Keyboard Trap (A):** 100% of menus, modals, tabs, drawers, and forms operate via `Tab`, `Shift+Tab`, `Enter`, `Space`, `Escape`, and arrow keys with zero traps.
- [ ] **2.4.1 Bypass Blocks (A):** First focusable element is a visible-on-focus `"Skip to main content"` link.
- [ ] **2.4.7 Focus Visible (AA):** Every interactive control renders an unmistakable `:focus-visible` indicator (>= 2px solid outline with >= 3:1 contrast).
- [ ] **2.4.11 Focus Not Obscured — Minimum (AA, NEW in 2.2):** Sticky headers, cookie banners, or floating footers NEVER completely hide the currently focused element (`scroll-margin-top` applied).
- [ ] **2.5.7 Dragging Movements (AA, NEW in 2.2):** Any drag-and-drop or slider control provides a single-pointer alternative (buttons or direct numeric input).
- [ ] **2.5.8 Target Size — Minimum (AA, NEW in 2.2):** All interactive pointer targets are at least **24x24 CSS px** (target **44x44 px** on primary controls) or adequately spaced.

### C. Understandable (Including Key WCAG 2.2 AA Additions)
- [ ] **3.1.1 Language of Page (A):** `<html lang="en">` (or matching BCP-47 tag) is set accurately.
- [ ] **3.2.6 Consistent Help (A, NEW in 2.2):** Help/contact links appear in the same relative order across pages.
- [ ] **3.3.1 Error Identification & 3.3.3 Error Suggestion (A/AA):** Form errors state what failed in plain text bound via `aria-describedby` and move focus or announce via `aria-live="polite"`.
- [ ] **3.3.7 Redundant Entry (A, NEW in 2.2):** Multi-step flows auto-populate or carry forward previously entered information within the same session.
- [ ] **3.3.8 Accessible Authentication — Minimum (AA, NEW in 2.2):** Login flows do NOT block password managers (`paste` enabled) and avoid cognitive puzzles without accessible alternatives (passkeys, magic links, or copy-paste OTP).

### D. Robust
- [ ] **4.1.2 Name, Role, Value (A):** Custom widgets (tabs, modals, comboboxes, toggles) expose accurate ARIA roles, `aria-expanded`, `aria-selected`, and `aria-controls`.
- [ ] **4.1.3 Status Messages (AA):** Toast notices, live score updates, and form confirmations use `role="status"` or `aria-live="polite"` without stealing keyboard focus.

## 3. Testing Protocol (Automated + Manual)

Automated tools catch roughly 30–40% of issues; manual verification is mandatory before claiming internal readiness:
1. **CI Automated Gate:** Run `axe-core` / Playwright accessibility assertions on critical routes (zero Critical or Serious violations).
2. **Keyboard-Only Walkthrough:** Complete signup, primary product workflow, and settings using keyboard only (mouse unplugged).
3. **Screen-Reader Spot Check:** Test primary workflow on **NVDA + Firefox/Chrome (Windows)** and **VoiceOver + Safari (macOS/iOS)**.
4. **Zoom & Motion Check:** Verify 200% browser zoom and `prefers-reduced-motion: reduce` support.

## 4. Public Accessibility Statement & VPAT / ACR Evidence

- [ ] Dated `axe-core` CI run report archived per release.
- [ ] Manual keyboard & screen-reader audit log with remediation tickets for any open gaps.
- [ ] Public Accessibility Statement page naming remediation contact (`[accessibility@company.com]`) and target response window (<= 5 business days).
- [ ] Draft VPAT 2.5 (WCAG edition) / Accessibility Conformance Report (ACR) maintained for enterprise procurement requests.
