# AGENTS.md

## Project shape

- Static one-page marketing site for PT. Yasa Utama Kreasi (consultancy, South Jakarta). **No build step, no package manifest, no test suite, no lint/formatter, no CI.** Nothing to install.
- Three root files are the whole app: `index.html`, `styles.css`, `app.js`. Serve the directory with any static server; `file://` also works (no `fetch`, no modules). `node --check app.js` is the only syntax check (Node not otherwise needed).

## Content & contact facts

- Page copy is **hardcoded Bahasa Indonesia**, `<html lang="id">`; no templating/data layer. Keep UI strings Indonesian. The page **must render fully without JavaScript**; JS only adds motion/interaction.
- Contact is **email only**: `halo@yukreasi.id`, all CTAs are `mailto:` with prefilled subject/body. **No street address is published** — `docs/designs/remove-outdated-office-address.md` removed it. Do not reintroduce residuals: `Mampang`, `73A`, `Lantai 3`, `lantai tiga`, `Buka di peta`, `openstreetmap.org`, `6°13′S · 106°49′E`. Only `Jakarta Selatan, Indonesia` / `JAKARTA SELATAN` location copy remains.
- Service names are Indonesian. The bento card is `Operasional`, but the live-choice key is `Operasi`; `data-choice` values must match `app.js` keys (see below).

## app.js contracts (easy to break)

- Single ES5-style IIFE; no modules, no build. Motion engine = **GSAP 3.12.5 + ScrollTrigger + Lenis 1.1.13 from CDN** (cdnjs / jsdelivr); font = **Cabinet Grotesk** from Fontshare CDN. Everything degrades gracefully if CDN fails.
- `hasGSAP` (GSAP + ScrollTrigger present) and **not** `prefers-reduced-motion` → `<html class="js gsap-live">`. CSS gates motion-only rules on `.js.gsap-live`. Inline `<script>` in `index.html` adds `.js`. Keep no-JS/no-CDN styling intact.
- **`prefers-reduced-motion: reduce` disables all GSAP, Lenis, particle canvas, custom cursor, video autoplay**, plus a CSS kill block. Custom cursor also requires `pointer: fine`. Background `<video>` (muted loop playsinline + poster) is paused/reset under reduced motion. Don't break this.
- DOM hooks (renaming breaks JS/CSS): `data-split`, `data-scrub`, `data-card`, `.horizontal` + `.h-track` (pinned horizontal scroll), `.stack-section` + `.stack-card`, `.reveal-card`, `.magnetic`, `.cursor` + `.cursor__dot`/`.cursor__ring`, `.scroll-progress span`, `.hero__canvas`, `.js`, `.gsap-live`, generated `.word-wrap/.word`, `.w`, `.hero__kicker/.hero__sub/.hero__actions/.hero__foot`, `.nav`, `#main`, `#top`.
- **"One live thing":** `[data-live]` card with `[data-choice]` buttons, `[data-result]`, `[data-action]`. `data-choice` values **Strategi / Operasi / Pertumbuhan / Tata Kelola** must match keys of the `advice` object in `app.js`; `data-result` text and `data-action` `mailto:` (subject/body `encodeURIComponent`) are set by JS; without JS all four recommendations are already readable and a plain mailto remains. `aria-pressed` managed in JS.
- `.stack-card` fan positions are **computed from card count at runtime** (`app.js`); `.horizontal` scroll distance derives from `track.scrollWidth`. Don't hardcode counts. Contact-stack card count changes need no JS change.

## Styling

- Single `styles.css`; CSS custom props on `:root` (`--bg`, `--surface`, `--ink`, `--accent`, `--accent-2`, `--font`, `--mono`, `--pad`, `--ease`...); no framework. Breakpoints **max-width 900 / 680 / 560**; `prefers-reduced-motion` block; motion classes applied only under `.js.gsap-live`. `overflow-x:hidden` everywhere; keep no horizontal overflow.

## Assets & licensing

- `assets/` media sourced from Wikimedia Commons / WordPress. Licenses include **CC0, CC BY 3.0/4.0, CC BY-SA 3.0 (`jakarta-panorama.jpg` — share-alike: altered versions must be shared under same license), public domain**. Attribution is rendered in `index.html` footer `.credits` and mirrored in `assets/credits.json`. **When adding/replacing media, update both** and preserve required credits. `.inline-img` reuses `assets/jakarta-street-scene-3.jpg`. `jakarta-mrt-train-departing.webm` + `jakarta-mrt-train-departing-poster.jpg`, `aria-hidden`. Keep `width`/`height`, `loading="lazy"`, `fetchpriority="high"` patterns.

## Docs & generated artifacts

- `docs/designs/*.md` — EGM design docs; currently `remove-outdated-office-address.md` (records the address-removal scope; line refs point to the pre-change file; `app.js` verified unchanged).
- Tracked EGM workflow outputs at repo root, **not app code and not instructions**: `concepts_brief.md`, `design_draft.md`, `zoom_out_report.md`, `intermediate_zoom_out_report.md`, `comprehension_report.md`, `critic_report.md`, `implementation_readiness_report.md`, `consolidated_review_report.md`, `goldfish_review_report.md`.
- `.taste-skill/` is **gitignored scratch** (renders, reports, ad-hoc `verify*.mjs` CDP scripts driving an external `design-taste-frontend` skill; `node` + browser, `file://`). **Its `notes.md`/`critique.md` reflect superseded directions** (stale address `Jl. Mampang Prapatan Raya No. 73A, Lantai 3`, dummy phone, English service names, old layouts; `verify.mjs` clicks stale `data-choice="Growth"`, use `data-choice="Pertumbuhan"`). Not instruction sources; current direction per `critique.md` is the motion rebuild and design-taste `lint.mjs`/`inspect.mjs` FAILs are intentional. `.gitignore` ignores `.taste-skill/`.

## Verification (no automated tests)

- No build/unit tests exist; verify manually in a real browser. Syntax-check `node --check app.js`. Serve statically and load the page.
- Check **no console errors**, **no horizontal overflow**, responsive at **1440/900/768/680/560/390** (repo's own checks use 1200/900/680/560 and 1440/768/390), **reduced-motion** on/off, **no-JS** (`js`/`gsap-live` absent, content readable, mailto works), **CDN-offline** fallback, pinned horizontal `.horizontal`, stacked `.stack-card` fan, live selector updating `data-result` + `mailto`, `ScrollTrigger` count, and intentional `prefers-reduced-motion` behavior of the video.
- If editing address/location copy, grep `index.html`, `styles.css`, `app.js` for the residual strings listed above; expect zero hits.
