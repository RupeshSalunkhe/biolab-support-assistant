# Test Results — BioLab Support Assistant

- **Application tested:** `index.html` (opened directly via `file:///.../biolab-support-assistant/index.html`, plus `http://127.0.0.1` check solely for Clipboard API permission grant)
- **Date tested:** 31 December 2026 (`2026-12-31`)
- **Automated browser:** Google Chrome `159.0.8154.113` (headless via Chrome DevTools Protocol + Node.js `v22.20.0`)
- **Not installed / unavailable in this environment:** Mozilla Firefox, Safari, physical mobile devices, NVDA/JAWS/VoiceOver screen readers.

---

## Functional, Security, Accessibility & Responsive Tests (Chrome)

| Test | Expected result | Actual result | Status |
|---|---|---|---|
| No external network requests | 0 requests to non-`file://` / non-`data:` origins | 0 external requests captured via CDP `Network.requestWillBeSent` | PASS |
| No JS exceptions or console errors | 0 runtime exceptions and 0 console errors | `exceptions=0, consoleErrors=0` | PASS |
| No browser storage used | 0 `localStorage` and `sessionStorage` items | `storageItems=0` | PASS |
| Initial UI state | Run field hidden, preview empty visible, output hidden, char count `0 characters`, clear confirm hidden, 7 FAQ items | All matched exactly on initial load | PASS |
| Empty submission validation | Blocks generation, shows `#form-alert`, focuses `#subject`, keeps output hidden | Alert visible, output remained hidden, focus moved to `#subject` | PASS |
| Invalid email format validation | Sets `aria-invalid="true"`, shows `#user-email-error`, focuses `#user-email` | `aria-invalid="true"`, error text visible, focus moved to `#user-email` | PASS |
| Valid email clears error | Entering valid email clears `aria-invalid` and hides `#user-email-error` | `ariaInvalid=null`, `errHidden=true` | PASS |
| Live character count | Updates dynamically (`1 character` singular, `47 characters` plural) | Showed `1 character` for `"A"` and `47 characters` for 47-char string | PASS |
| Conditional Run number field | Hidden by default, shown for `Run-related question`, hidden for `Technical problem` | `shownForRun=true`, `hiddenForTech=true` | PASS |
| Full message generation | Shows preview with all populated fields in expected order and focuses Copy button | All 12 expected lines present, focus moved to `copy-btn` | PASS |
| Preview textarea auto-sizing (no clipping) | Full generated message fits without vertical clipping | `scrollHeight=559`, `clientHeight=559`, `clipped=false` (visually confirmed in screenshot) | PASS |
| Run number omitted when not run-related | Switching category from `Run-related question` to `General question` omits `Run number:` | `containsRunLine=false` | PASS |
| Empty optional fields omitted cleanly | Submitting only Subject omits Name, Organisation, Email, Category, Run, Description, Additional info | Output contained only `Subject: Quick question`, greeting, and closing | PASS |
| HTML/XSS injection prevention | `<img src=x onerror="window.__xss=true">` rendered strictly as literal text; no script runs | `xssTriggered=false`, `injectedImgs=0`; literal text visible in preview screenshot | PASS |
| Copy button — blocked clipboard fallback (`file://`) | Does not claim false success; selects text and instructs user to press Ctrl+C / Cmd+C | Shown warning banner (`status-banner is-warning`) with manual copy instructions | PASS |
| Copy button — Clipboard API success (`http://127.0.0.1` with permission granted) | Copies exact text to clipboard and displays green success banner | `status-banner is-success`; clipboard text matched `prepared-message.value` (CRLF normalized on Windows) | PASS |
| Edit button behavior | Preserves all entered field values and returns focus to `#user-name` | `activeId="user-name"`, `nameVal="Alex Example"` | PASS |
| Clear form confirmation + Escape cancel | Opens inline confirm, focuses Cancel, `Escape` closes it, keeps values, restores focus to Clear | `expanded="true"` -> `Escape` closed panel, restored focus to `clear-btn`, values preserved | PASS |
| Clear form confirmed | Resets all fields, hides preview, shows empty state, resets char count, focuses `#user-name` | All fields empty, `0 characters`, preview hidden, empty state visible, focus on `#user-name` | PASS |
| Accessibility: labels, skip link, `lang`, heading hierarchy | All controls have `<label for>`, skip link exists, `lang="en"`, no skipped heading levels | `9` controls, `0` unlabeled, headings `[1,2,3,3,3,4,4,4,4,4,4,3]`, `hasSkip=true`, `hasLang=true` | PASS |
| Keyboard accordion toggle (`Enter` & `Space`) | First `<summary>` opens on `Enter` and closes on `Space` | `openAfterEnter=true`, `closedAfterSpace=true` | PASS |
| Keyboard `Tab` sequence through form | Sequential focus moves `user-name` → `organisation` → `user-email` → `category` → `subject` → `description` → `additional-info` | Exact sequence confirmed via CDP key events | PASS |
| Responsive width `375px` (initial) | No horizontal overflow | `innerWidth=375, scrollWidth=375, overflow=false` | PASS |
| Responsive width `375px` (run field + preview open) | No horizontal overflow; full-width stacked buttons | `overflow=false` (visually confirmed in `mobile_375_full.png`) | PASS |
| Responsive width `768px` | No horizontal overflow | `innerWidth=768, scrollWidth=753, overflow=false` | PASS |
| Responsive width `1440px` | No horizontal overflow; clean two-column layout | `innerWidth=1440, scrollWidth=1425, overflow=false` (visually confirmed in `desktop_initial.png` & `desktop_prepared_full.png`) | PASS |

---

## Visual Inspection Summary (Screenshots Reviewed)

- The screenshots named in the original test pass document the earlier blue version and do not reflect the final DNA-themed visual styling.
- Current browser retest opened `index.html` directly via `file://`; the page shows the light blue laboratory palette, inline DNA artwork in the hero and empty preview, white cards, and a plain (non-capsule) "Prepares text only" indicator. The hero helix stays clear of the opaque privacy notices.
- At 375px, the hero and form remain legible, the form action fills the available card width, and no horizontal overflow occurs. At 768px the layout remains single-column; at 1440px the form and preview use two columns.

## Retest After Visual Revision (31 December 2026)

| Test | Expected result | Actual result | Status |
|---|---|---|---|
| Standalone page and JavaScript syntax | Opens from `file://`; one inline `<style>`, one inline `<script>`, no external CSS/JS; script parses | Direct browser load succeeded; structure counts were 1 / 1 / 0; `node --check` passed | PASS |
| Responsive widths after redesign | No horizontal overflow at 375px, 768px, or 1440px | All three widths reported `overflow=false`; at 375px the primary action matched the form width | PASS |
| Keyboard-only category and form submission | Arrow keys select Run-related category; Enter submits generated request | Run number field appeared; Enter generated expected subject and category | PASS |
| Keyboard copy action | Enter activates copy and reports a truthful result | Clipboard copy succeeded and a success status appeared | PASS |
| Keyboard accordion and clear confirmation | Enter/Space toggle FAQ; Escape cancels clear; confirmation clears | FAQ opened and closed; Escape preserved data; confirmed clear reset the form and preview | PASS |
| DNA artwork and status presentation | DNA illustration is inline; status notice has no capsule background or rounded container | Browser computed styles confirmed embedded SVG artwork, transparent status background, and `0px` border radius | PASS |
| Cursor-follow glow and reduced motion | Glow follows mouse without intercepting interaction; reduced-motion mode disables it | Mouse movement updated the glow position; `pointer-events:none`; reduced-motion emulation hid the effect; no browser errors | PASS |
| Liquid-glass surfaces and button motion | Glass effect has a fallback surface; hover gives a restrained lift/sheened transition; reduced motion suppresses motion | Browser computed glass filters on cards/header; hover transform and sheen position changed; reduced-motion emulation removed DNA animation and reduced button transitions | PASS |

---

## Tests Requiring Manual Verification

| Test | Expected result | Actual result | Status |
|---|---|---|---|
| Mozilla Firefox (latest desktop) | Layout, form validation, Clipboard API/fallback, and `<details>` accordion work identically | Firefox is not installed in this environment | MANUAL CHECK REQUIRED |
| Microsoft Edge / Safari | Identical layout, keyboard focus, and copy/fallback behavior | Edge is installed but was not automated in this session; Safari unavailable on Windows | MANUAL CHECK REQUIRED |
| Real mobile device (iOS Safari / Android Chrome) | Touch targets (`>= 44px`), virtual keyboard scrolling, and manual copy-paste work smoothly | Tested only via Chrome desktop responsive emulation (`375×812`) | MANUAL CHECK REQUIRED |
| Screen reader (NVDA / JAWS / VoiceOver) | Form labels, `aria-describedby` hints, error alerts, and `aria-live` announcements read clearly | No screen reader software available in this environment | MANUAL CHECK REQUIRED |
| Manual `file://` clipboard copy on user's Chrome | Clicking **Copy message** either copies cleanly or clearly offers selected fallback text | Headless Chrome blocked `file://` clipboard and correctly triggered the warning + selection fallback; test interactively in a visible browser window | MANUAL CHECK REQUIRED |
| Contrast ratio audit in DevTools / axe | All text and controls meet WCAG AA (`>= 4.5:1`) | Checked key revised pairs: muted text 4.52:1, hero kicker 4.75:1, intro description 4.96:1, optional label 5.02:1, primary button 6.41:1; full automated axe audit not run | MANUAL CHECK REQUIRED |
