# ElectroRed AI — Phase 1 (frontend only), delivery 2

Vanilla HTML/CSS/JS kept. No framework, no new dependency, no backend / Firebase / API / simulation-engine change.

## Architecture (from the audit)
Pages: index, about, privacy, terms, contact, auth, login, chat, settings. Shared: `assets/lang.js` (AR/EN + theme), `brand.js` (H logo), `styles.css`. Chat: `chat.html` (Firebase from CDN, marked, KaTeX, highlight.js, mammoth, SheetJS, JSZip), `api/chat.js` (Vercel function), `sim.js` + `simui.js` (simulator).

## New files
`assets/chat-polish.css` · `assets/chat-extras.js/.css` · `assets/projects-data.js` · `assets/landing-extras.js` · `assets/landing.css` · `assets/footer.js` · `assets/doc-pages.css/.js` · `assets/contact-form.js` · `tests/e2e-chat.py` · `tests/e2e-public.py`

## Modified files
- `chat.html`: Lucide-style SVG icons replace emoji (message actions, code tools, attachment chips); 2.5 MB check in `attachFile`; `/simuler` text rewrite; includes for the new assets. Rendering, auth and simulation code untouched.
- `index.html`: new sections, curated What's New, separate Coming Soon, hero workspace mock, CTA text, nav link, footer.
- `contact.html` (form UI + footer), `privacy.html`, `terms.html` (sticky contents, section cards, contact callout), `about.html` (footer, removed old footer ids), `assets/lang.js` (first-visit English + dark).

## What changed in this round
- **Chat:** assistant replies are full-width with a brand avatar (no box); user bubbles refined; headings, quotes, tables, inline code restyled; display equations framed; code blocks have a header bar with language label, Copy and Download; three-dot thinking state; error replies get a red accent bar; sim and file cards share one frame; attachment chips/preview use line icons; composer, toolbar and mobile layout polished; subtle fade-in (off under reduced motion).
- **Contact:** real form (name, email, topic, message) with labels, inline validation, ARIA error messages and counter. **It does not send email.** "Open email draft" opens the visitor's email app (`mailto:`) and "Copy message" copies the text. The success message only says the draft was opened. `ER_CONTACT_ENDPOINT = null` in `assets/contact-form.js` is the Phase 2 hook.
- **Privacy / Terms:** wording unchanged; new layout only.
- **Projects:** 8 hand-built SVG schematics from one symbol library: Ohm's law, Kirchhoff/divider, Graetz bridge (load inside the bridge, correct diode polarity), inverting op-amp, NPN with divider bias, TRIAC, thyristor (SCR), zener regulator. TRIAC and thyristor are now separate cards; "Basic electronic circuits" was dropped to keep eight.
- **Landing:** hero workspace mock (labelled "Illustrative preview"), CTAs "Start with AI" / "Explore features", sticky blurred header, consistent section spacing and dividers, footer alignment fix.

## Tests actually executed (headless Chromium via Playwright, in my sandbox)
Run `python tests/e2e-chat.py` and `python tests/e2e-public.py`.
- `e2e-chat.py` — **41/41 passed.** Loads the real `chat.html` with Firebase (`assets/firebase.js`, `analytics.js`) and `/api/chat` **stubbed**. Covers: no JS errors; welcome screen; Projects (8 items, click fills composer); `/simuler` menu, Tab-complete and the rewritten request body; markdown/table/KaTeX/code-block rendering; existing simulation renders and its slider changes readings; copy feedback; SVG action icons; guest has attach disabled; signed-in (stubbed user): 3 MB PDF and 2.6 MB PNG rejected with the banner inside the real upload path, 1.5 MB PDF and small TXT accepted, TXT sent as an attachment in the request; HTTP 500 and 429 error bubbles; Share dialog (open, view-only default, Create link disabled, Esc closes and restores focus); every visible control has an accessible name; mobile (390), tablet (820), desktop in EN and AR: no horizontal overflow, correct `dir`, no JS errors.
- `e2e-public.py` — **48/48 passed.** 5 public pages × 3 viewports × EN/AR: no JS errors, no overflow, footer, `dir`. Landing: 8 distinct project SVGs, TRIAC/thyristor separate, Coming Soon separate, CTA text, first-visit English, resources search disabled, keyboard Tab sequence with visible focus, language toggle to RTL. Contact: empty/invalid/valid states, focus on first error, "draft" (never "sent") wording. Privacy: scrollspy and callout.

## NOT tested / limitations (be aware)
- Real Firebase sign-in (Google/email), Firestore persistence, and real AI answers from `/api/chat` (no credentials/network): **auth was not tested against the real service.** I only confirmed that the page code still runs with a stubbed signed-in and guest user. Test login manually.
- highlight.js had no local copy, so code **syntax colouring** was not exercised (the block layout, label and buttons were). mammoth/SheetJS (.docx/.xlsx reading) also not exercised; the 2.5 MB check runs before them.
- The microphone/voice button, drag-and-drop, edit/regenerate/feedback buttons and PWA install were not tested.
- Light theme was not visually reviewed (only dark); Safari/Firefox not tested (Chromium only). Keyboard testing is limited to Tab order / focus ring / Esc; no screen-reader run.
- Server-side 2.5 MB enforcement is Phase 2; the limit is client-side only.
- "Desktop-installable PWA" is still not advertised: there is a manifest but no service worker, and installability was not verified.
- Pending backend (nothing faked): contact email sending, share links, saved/public/community projects and moderation, resources database (search box disabled), Android app.
- Explore project sends a ready question to the assistant; it does not open a saved project. `chat.html?project=<id>` pre-fills the same question (a signed-out visitor may be redirected first and lose it).

## Windows PowerShell
```
cd path\to\Electronic-Engineering-AI-Workspace-main
python -m http.server 8000          # static pages (landing, contact, privacy, terms)
# or, to include /api/chat:  npx vercel dev
```
Open http://localhost:8000. Optional automated tests (once): `pip install playwright` then `python -m playwright install chromium`, then `python tests\e2e-public.py` and `python tests\e2e-chat.py` (the chat test needs local copies of marked/katex; without them it still runs but rendering checks may fail).
Manual checks: first visit English + dark; AR toggle; Projects cards; contact form states; sign in, send a message, attach files below and above 2.5 MB, type `/simuler`, open Share; check mobile with DevTools device mode.
Do not bump APP_VERSION / API_VERSION: no API change was made.
