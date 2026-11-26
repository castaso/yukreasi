# Remove Outdated Office Address

* **Author:** acer
* **Date:** 2026-11-26

## Overview

The company's street address — Jl. Mampang Prapatan Raya No. 73A, Lantai 3 — is no longer valid, and a new one is not ready. The owner wants the old address removed from the website now, with nothing put in its place. The site is a static Indonesian-language company page in three files: `index.html`, `styles.css`, and `app.js`. The request sounds like a simple content deletion, but two of the affected items are layout-bearing elements, so it is not a pure text edit.

## Analysis

Seven reviewers stress-tested the plan. They agree the direction is right — publishing a wrong address is worse than publishing none — but the plan as written is incomplete. The main points, with overlap removed:

**The change as described would leave the invalid detail on the page.** The heading at `index.html:176`, "Jakarta Selatan, lantai tiga," still states the third floor that the LANTAI card deletes. My working hypothesis listed this as an "open question," but every reviewer treats it as a blocker: the page would still publish the exact claim the change exists to remove. The heading is also the section's accessible label via `aria-labelledby="stack-title"`, so the stale text sits in the semantic anchor, not just decoration. It must be rewritten to a city-level statement, keeping `id="stack-title"`, and the leftover `<br>` removed.

**"Remove it from the card" is ambiguous, and the literal reading breaks the card.** `index.html:118-122` is a full bento tile ("TEMPAT KAMI BERADA"). Stripping only its paragraph and link leaves a location label with no location. The whole card should be deleted, along with the entire "Buka di peta" anchor — its URL still carries the address in encoded form.

**The deletion leaves a hole in the desktop grid and dead CSS.** The bento is a four-column dense grid whose six cards fill it exactly; `card--find` fills the last two cells of row three. Removing it leaves those cells empty above 900px, and `grid-auto-flow:dense` cannot backfill a trailing gap. Below 900px there is no hole, so a phone-only check would miss it. An explicit fix is needed (for example make `card--live` span all four columns, with the matching breakpoint reset), plus a decision on the unused selectors (`.card--find`, `.card--find>span`, `.card--find p`, `.card__link`, the `.card--find` rule in the 900px query) and the `--surface-2` token whose only consumer is that card.

**The contact stack loses half its cards and its shape.** Removing ALAMAT and LANTAI leaves PERUSAHAAN and JAM KERJA. `app.js:155-171` builds the card fan from `cards.length`, so nothing throws, but the spread drops to ±48px inside a fixed 520px container. The result is two cards with large empty bands. A decision is needed: reduce the container height, widen the spacing, or repurpose the section. The labels "TEMUKAN KAMI" and "TEMPAT KAMI BERADA" and the stack's `aria-label` still promise location detail that no longer exists.

**The footer needs a rewrite, not a cut.** `index.html:197` ends with the street address. Deleting the clause mechanically leaves "…yang jelas. Jakarta Selatan." Rewrite the sentence deliberately.

**The address is hardcoded in six places, two of them search traps.** `index.html:120` (full string), `121` (encoded in the OSM URL), `176` ("lantai tiga"), `179`, `180`, and `197`. A search for "Mampang Prapatan" misses the encoded link; a search for "Lantai 3" misses "lantai tiga." The plan nearly missed the heading for exactly this reason. Use a six-location checklist for both editing and verification. Do not move the copy into a JS data object: the site is explicitly no-JS-first, so a JS-only source would break the fallback. Co-locate the strings in one marked HTML block with an update comment, or accept the duplication and keep the checklist.

**Two scope assumptions are not verified.** The coordinates at `index.html:46` (6°13′S · 106°49′E) are a precise point, not a word-level city name. They need an explicit classification as branding or location data. And "keep Jakarta Selatan because it is presumably still accurate" is an assumption: if the company left the district, every preserved string is stale (meta description, title, hero kicker, hero sub, footer top, footer paragraph). Confirm the district before treating these as safe.

**No acceptance or follow-up is recorded.** Nothing records that an address-free site is acceptable, and no task exists to insert the valid address when it is ready. Rollback is simple — one commit revert — but only if the change stays in a single atomic commit. Verification is manual: check at 1200px, 900px, 560px and with reduced motion, and confirm no residual strings ("Mampang", "73A", "Lantai 3", "lantai tiga", "Buka di peta", "openstreetmap.org"). A cache-purge step is unverified because no deploy config was in scope.

**The tension worth naming:** some reviewers want an honest short line ("Alamat baru belum tersedia; hubungi kami") or a city-level map link so visitors still have a next action. Others say any placeholder violates YAGNI and creates a string that must be removed later. Both groups agree that pure silence is the weakest option; they disagree on whether a temporary line is worth its own staleness risk.

## Accepted Replacements

These replacements were reviewed and accepted by the owner. They keep the owner's scope: no new address, no placeholder, minimal copy changes, and the site stays readable without JavaScript.

1. **Section heading (`index.html:176`)** — change `Jakarta Selatan,<br>lantai tiga.` to `Jakarta Selatan.` This drops the invalid floor, keeps a true city-level statement, keeps `id="stack-title"` so the section's `aria-labelledby` still resolves, and removes the orphaned `<br>`.
2. **Section kicker (`index.html:175`)** — change `TEMUKAN KAMI` ("Find us") to `HUBUNGI KAMI` ("Contact us"). The section will hold only company name and working hours, so "find us" over-promises. Alternative: keep `TEMUKAN KAMI` if you want to hold the label for when the address returns.
3. **"TEMPAT KAMI BERADA" card (`index.html:118-122`)** — delete the whole card, including the "Buka di peta" anchor; no replacement card. To close the desktop grid hole, change `.card--live` to `grid-column:span 4` at the default breakpoint (`styles.css:114`) and reduce the ≤900px rule at `styles.css:219` to `.card--live{grid-column:span 2}`. Remove the now-dead selectors at `styles.css:115,135-138,219` and the `--surface-2` token at `styles.css:4` (its only consumer is that card).
4. **Contact stack (`index.html:175-182`, `styles.css:174,231`, `app.js:155-171`)** — keep PERUSAHAAN and JAM KERJA; reduce `.stack` height from 520px to 320px at default and from 440px to 280px at ≤900px. Keep the fan animation: `app.js` computes from `cards.length`, so two cards work without a JS change.
5. **Footer paragraph (`index.html:197`)** — change `Konsultan untuk klien yang ingin langkah berikutnya yang jelas. Jl. Mampang Prapatan Raya No. 73A, Lantai 3, Jakarta Selatan.` to `Konsultan untuk klien yang ingin langkah berikutnya yang jelas.` This removes the address without leaving a dangling "Jakarta Selatan." fragment.
6. **Hero kicker coordinates (`index.html:46`)** — change `6°13′S · 106°49′E · JAKARTA SELATAN` to `JAKARTA SELATAN`. The coordinate pair is a precise point, not a word-level city name; removing it avoids keeping a location pin that may belong to the old office. Judgment call — keep it if you are certain it is only decoration.
7. **Address-free site and follow-up** — add no placeholder line; the existing email CTAs become the only contact path. Record a follow-up task to insert the valid address at all six known locations when it is ready, so a temporary removal does not become permanent.
8. **Jakarta Selatan accuracy** — treat as still accurate; leave the meta description, title, hero sub, and footer top unchanged. The owner confirmed this assumption. If the company leaves the district later, all of them become stale and the scope must expand.

## Goals vs. Non-Goals

* **In-Scope Goals:** Remove every copy of the invalid street address and its map link from `index.html`; rewrite the "lantai tiga" heading; rewrite the footer sentence; keep the page coherent by resolving the grid hole and the contact-stack layout; verify no residual address strings across all three files.
* **Out-of-Scope Non-Goals:** No new address or placeholder address; no config, templating, or CMS layer; no changes to email CTAs, meta description, title, or general Jakarta Selatan branding pending confirmation; no deploy or cache work beyond verification; no changes to the motion engine or the no-JS fallback.

## Alternatives Weighed

* **Keep the card but empty it** — rejected: leaves a "TEMPAT KAMI BERADA" label with no content, worse than a clean removal.
* **Remove only the visible text, keep the map link** — rejected: the OSM query string still carries the full invalid address.
* **Add an "address coming soon" placeholder** — rejected for now by the owner (no replacement wanted) and flagged as a YAGNI and staleness risk by the codebase-details and zoom-out reviewers; kept as an open option by the comprehension, design, and inventive-catalyst reviewers.
* **Add a city-level map link ("South Jakarta", no street)** — weighed: preserves the route affordance without inventing an address; not chosen yet.
* **Move location copy into a JS data object** — rejected: breaks the site's explicit no-JS-first fallback.
* **Add a config or templating layer** — rejected as speculative complexity for a static one-pager.

## Key Decisions & Staging for Next Steps

* **Owner-decided:** remove the invalid address, no replacement, keep it simple.
* **Resolved by review:** the "lantai tiga" heading is a required change, not an open question; delete the whole card and the whole map anchor; the HTML-only scope must expand to CSS/layout and the footer rewrite.
* **Owner-confirmed:** the accepted replacements in the section above settle the heading copy, kicker, grid-gap treatment and dead-CSS removal, contact-stack layout, footer rewrite, coordinate removal, and treating Jakarta Selatan as accurate. No placeholder line will be added.
* **Handoff:** this brief feeds `egm-draft` for a formal design before any edits.
