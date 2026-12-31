# BioLab Support Assistant

**Task ID:** SWE-BR-14-16
**Tagline:** *Write a clearer support request in minutes.*

A simple, self-contained HTML helper that guides [BioLab.run](https://biolab.run/contact) visitors through the information needed to prepare a helpful support request. **It prepares text only** — it never sends emails, submits forms, or transmits data anywhere.

---

## Objective

Review the public BioLab.run contact page (`https://biolab.run/contact`), identify what a first-time visitor would still wonder, and provide a lightweight, accessible, single-file web tool grounded strictly in verified official facts.

---

## Features

- **Guided 8-field form** covering:
  1. Your name (optional)
  2. Organisation name (optional, referencing official Section 01 guidance)
  3. Email address (optional, format-validated only if entered)
  4. What do you need help with? (clearly labelled *suggested helper categories*, not official BioLab categories)
  5. Run number (conditional — shown only when **Run-related question** is selected, citing `R-0003` strictly as an example from the official page)
  6. Subject (placeholder clearly labelled as an example)
  7. Describe your question or problem (with clearly labelled *suggested writing prompts* and a live character counter)
  8. Additional information (optional, with an explicit privacy warning grounded in Section 02 of the official page)
- **Plain-text message generator** that omits empty fields, omits the run number when not run-related, preserves user text verbatim, and renders safely via `.value` to prevent HTML/XSS injection.
- **Copy to clipboard** using the Clipboard API with an honest fallback (`execCommand('copy')` check and manual text-selection notice if blocked — never shows a false success message).
- **Subtle cursor-follow glow** on mouse-capable devices; it preserves the native cursor and is disabled when reduced motion is requested.
- **Visual polish** with inline DNA artwork, translucent glass-like surfaces, and restrained button sheen/lift animations that respect reduced-motion preferences.
- **Edit & Clear confirmation**: Edit returns focus to the form while keeping all entered values; Clear form opens an accessible inline confirmation panel (cancelable with `Escape`).
- **Official BioLab.run contact information panel** displaying only facts verified on 31 December 2026.
- **Before contacting BioLab** accessible accordion answering 7 common visitor questions using verified official facts only, explicitly marking missing details as *"not specified on the current contact page."*
- **Zero external dependencies** — no CDN assets, webfonts, images, frameworks, backend, or tracking.

---

## Technology Used

- HTML5
- CSS3 (embedded `<style>`)
- Vanilla JavaScript (embedded `<script>`)

No React, Next.js, Vite, CSS frameworks, backend, database, external APIs, or email services.

---

## How to Open the Tool

1. Navigate to the `biolab-support-assistant` folder.
2. Double-click `index.html` (or drag it into a modern browser such as Chrome, Edge, or Firefox).
3. No installation, build step, or local server is required.

---

## How to Use the Form

1. Fill in whichever fields apply to your request (all blank optional fields are omitted from the output).
2. If you pick **Run-related question**, the optional **Run number** field appears.
3. Click or press Enter on **Prepare support request**.
4. Review the generated message under **Your prepared support request**.
5. Select **Copy message**, then paste it manually into your email app (to `hi@biolab.run`) or into BioLab's official WhatsApp (`+1 555-939-3969`, messages/calls only — never send patient information, results, or passwords on WhatsApp).
6. Use **Edit** to adjust any field without losing your text, or **Clear form** to reset after confirming.

---

## Accessibility Features

- Semantic HTML5 landmarks (`header`, `main`, `section`, `footer`) and strict heading hierarchy (`h1` → `h2` → `h3` → `h4`).
- Skip-to-main-content link for keyboard users.
- Explicit `<label for="...">` associations for every form control and preview textarea.
- Visible `:focus-visible` focus rings across all interactive elements.
- Logical tab order, no keyboard traps, and native `<details>`/`<summary>` accordion toggles supporting `Enter` and `Space`.
- Accessible inline clear-form confirmation supporting `Escape` to cancel and restoring focus cleanly.
- `aria-invalid`, `aria-describedby`, `role="alert"`, and a polite `aria-live` region for validation and copy status announcements.
- Color is never the sole indicator of status (paired with text labels and borders).
- Respects `prefers-reduced-motion: reduce`.

---

## Privacy & Security

- Runs 100% locally in your browser.
- Sends zero network requests (`0` external requests verified in headless Chrome).
- Uses no `localStorage`, `sessionStorage`, cookies, or analytics.
- Escapes/isolates all user input by writing only to `.value` / `textContent` (never `innerHTML`).
- Prominently reminds visitors that the tool only prepares text and warns against entering passwords, patient information, or sensitive results (citing Section 02 of `https://biolab.run/contact`).

---

## Known Limitations

- Does not send emails or submit tickets automatically (by design).
- On `file://` URLs, some browsers restrict the async Clipboard API; when blocked, the tool transparently selects the message text and instructs the user to press `Ctrl+C` / `Cmd+C`.
- Mozilla Firefox, Safari, physical mobile touchscreens, and assistive screen readers (NVDA/JAWS/VoiceOver) were not available in the automated test environment and require manual verification (see [TEST_RESULTS.md](TEST_RESULTS.md)).
- Reflects `https://biolab.run/contact` as reviewed on **31 December 2026** (page effective date: 22 December 2026). Future updates to the official page should be reflected manually.

---

## Supporting Deliverables

- [PAGE_FACTS.md](PAGE_FACTS.md) — Verified facts extracted from `https://biolab.run/contact`.
- [PAGE_IMPROVEMENTS.md](PAGE_IMPROVEMENTS.md) — Three suggested improvements to the original contact page.
- [TEST_RESULTS.md](TEST_RESULTS.md) — Honest log of automated Chrome tests and manual checks still required.
