# Remove Outdated Office Address

* **Author:** acer
* **Status:** Draft
* **Date:** 2026-11-26
* **Actors:** "Owner" and "author" in this document refer to the site owner who approved the scope; the author is recorded as acer.

--------------------------------------------------------------------------------

## Overview

PT. Yasa Utama Kreasi is a consultancy in South Jakarta. Its website currently prints a street address — Jl. Mampang Prapatan Raya No. 73A, Lantai 3 — that the company no longer occupies. A replacement address does not exist yet. This design removes the stale address text and map link from the site now and adds no placeholder, so the site no longer publishes the stale address text or map link. It edits two static files, `index.html` and `styles.css`; `app.js` is verified unchanged. It also fixes the layout gaps the removal creates, because the address sits inside layout-bearing elements, not just text.

The location text to remove is six street/floor copies in three forms: a literal string, a percent-encoded URL parameter, and a spelled-out floor name. There is also one separate hero-coordinate pair (`6°13′S · 106°49′E`) that is removed to match the city-only framing; it is not a future address slot. All six street/floor copies are at `index.html:120, 121, 176, 179, 180, 197`.

## The Problem

The site publishes an address the company no longer uses. A visitor who follows the "Buka di peta" link, reads the footer, or looks at the contact cards is sent to the wrong place. Following the map link or footer address would send a visitor to an office the company no longer occupies.

Removing the address is not a single text deletion. The address appears as six street/floor copies in three forms that defeat a plain search: a literal string, a percent-encoded URL parameter, and a spelled-out floor name. One copy was nearly missed during planning. A partial removal would leave a false claim on the page — for example, a heading that still says the office is on the third floor after the "LANTAI" card has been deleted.

The address also props up two layout elements. The "TEMPAT KAMI BERADA" tile fills a specific cell in a four-column grid; deleting it leaves an empty cell on desktop. Two of the four contact-stack cards are the address and the floor; deleting them leaves two cards inside a container sized for four. A text-only edit would leave a visibly broken page.

The business value is narrow: the site stops giving wrong directions and stays coherent while the company has no valid address to publish. Email remains the contact path.

## Goals

* Remove all six street/floor copies of the invalid address, including the encoded address in the map URL, so no stale location claim remains.
* Rewrite the affected copy — the section kicker, heading and footer sentence — using the exact target strings in the implementation steps, and keep the section's accessible-label association working.
* Keep the page visually coherent: close the desktop grid hole and resize the contact stack for two cards.
* Remove the CSS that becomes unused once the "TEMPAT KAMI BERADA" card is deleted.
* Verify across all three files at 1200px, 900px, 680px and 560px widths that no address string survives and no layout regression is introduced.
* Record a follow-up that restores the deleted structures and adds the valid address at all six text locations when it is ready.

## Non-Goals

* No new or placeholder address, and no "address coming soon" line. The existing email calls to action stay as the only contact route.
* No config, templating, or CMS layer for location copy. The site stays readable without JavaScript.
* No changes to the meta description, page title, hero sub, or the footer-top label `JAKARTA SELATAN, INDONESIA` at `index.html:194` — the owner confirmed the district is still accurate. The address clause in the footer paragraph at `index.html:197` is removed by the plan below.
* No changes to `app.js`: the fan animation already computes from the card count, so two cards need no code change.
* No deploy or cache-purge work beyond manual verification. Verification is on the working tree and any preview environment; production publishing is not part of this change. No deploy configuration was in scope.

--------------------------------------------------------------------------------

## Technical Plan

### Shape of the change

This is a static content edit with two layout consequences. There are no new components, no build step, no API changes, and no JavaScript changes. `index.html` carries every copy of the address; `styles.css` carries the two layout rules that need adjusting. `app.js` is read-only for this change because its fan animation derives from the number of cards present at runtime.

All location copy is hardcoded in `index.html`; there is no data layer, build step or API. The change removes the stale strings and map link, closes the bento grid hole by widening the live card, resizes the contact stack for two cards, and removes CSS left with no consumer. `app.js` is unchanged because its fan reads the card count at runtime. Without GSAP the stack cards overlap at center; this is pre-existing and unchanged by this edit. Exact strings, selectors and pixel values are given once in the Detailed Implementation Plan.

The removal is a set of direct edits, not generated values, because the site has no data layer and must render without JavaScript. After the edits, no string in the three files should contain "Mampang", "73A", "Lantai 3", "lantai tiga", "Buka di peta", "openstreetmap.org", or the coordinate pair "6°13′S · 106°49′E".

### Layout consequences and fixes in `styles.css`

**Bento grid.** The grid is four columns wide with `grid-auto-flow:dense`; its six cards exactly fill a 4×3 layout. `card--find` occupies row three, columns three and four. Removing it leaves a trailing two-cell hole that `grid-auto-flow:dense` cannot backfill. Fix: make `card--live` span all four columns at the default breakpoint, and in the ≤900px breakpoint keep `card--live` at a two-column span. This fills the row on desktop without changing the two-column layout.

**Dead CSS.** With the card gone, these rules have no consumer: `.card--find` at line 115, the `.card--find` justification rule at 135, `.card--find>span` at 136, `.card--find p` at 137, `.card__link` at 138, and the `.card--find` entry in the ≤900px rule at 219. The `--surface-2` token at line 4 is used only by `.card--find`, so it can be removed as well. `.card p` at line 123 stays; the `.card--strategy` and `.card--operations` cards in `index.html` still use it.

**Contact stack.** Reduce `.stack` height from 520px to 320px at the default breakpoint and from 440px to 280px in `@media (max-width:560px)` (`styles.css:231`), where the 440px rule actually lives; do not add a rule to the ≤900px block. With two cards, `app.js` computes `mid = 0.5` and rest positions of ±48px; each card is 150px tall at the default breakpoint and 170px at ≤560px, so 320px holds the default fan without large empty bands. At ≤560px a two-card fan spans about 272px, so 280px leaves little slack — confirm the value visually at 560px and raise it if the cards crowd. No JavaScript change is needed.

### Change flow

```text
BEFORE
  Hardcoded location text (6 address copies + 1 coordinate pair)
    ├─ index.html:46   hero kicker: coordinates + city
    ├─ index.html:120  bento card paragraph
    ├─ index.html:121  OpenStreetMap URL (address encoded)
    ├─ index.html:176  heading: "lantai tiga"
    ├─ index.html:179  ALAMAT card
    ├─ index.html:180  LANTAI card
    └─ index.html:197  footer paragraph
              │
              └─> Browser renders it; map link sends visitor to wrong office

AFTER
  City-level text only ("Jakarta Selatan")
    ├─ hero kicker: "JAKARTA SELATAN"
    ├─ bento: card--find removed; card--live spans 4 columns
    ├─ stack: HUBUNGI KAMI / "Jakarta Selatan." + 2 cards
    └─ footer: one sentence, no address
              │
              └─> Email CTAs are the only contact path

  styles.css ──> span fix, dead rules removed, stack height reduced
  app.js     ──> unchanged; fan reads cards.length at runtime
```

### Why no central data layer

See Alternatives E and F for the rejected data-layer and config-layer options; the accepted trade-off is to keep the duplication visible and control it with the checklist and follow-up task.

## Risks & Mitigations

* **Incomplete removal** — the address exists as a literal string (`index.html:120`), a percent-encoded URL parameter (`index.html:121`), a spelled-out floor name (`index.html:176`), and three other copies. Mitigate with the residual-string check and the seven-location inventory in the Overview. A missed copy leaves a false location claim on the page.
* **Layout regression** — deleting a grid card and two stack cards leaves a trailing bento cell and a container sized for four cards. Mitigate with the `.card--live` span change, the stack-height edits, and the width checks at 1200/900/680/560px.
* **Residual duplication** — location copy stays duplicated across `index.html`, and the checklist plus follow-up are manual controls. When the valid address is added, all six text slots must be updated together. A missed slot will put the site back into an inconsistent state. This risk is accepted deliberately: a build or data layer would add machinery to a one-page static site that must render without JavaScript.
* **Contact-section label** — `HUBUNGI KAMI` labels company contact details; the section's `aria-label` is `Detail kontak perusahaan` and the page's email calls to action remain in the hero, navigation and footer. No new contact action is added in this change.

--------------------------------------------------------------------------------

## Alternatives Considered

### Alternative A: Keep the card but empty it

* **Pros**: Preserves the grid cell and the card's visual rhythm; no CSS rebalancing is needed.
* **Cons**: Leaves a "TEMPAT KAMI BERADA" ("Where we are") label with no address and no map link under it. A heading with no content reads as broken, and assistive technology announces a label with no value.
* **Reason for Rejection**: A labeled card with no content is a worse outcome than a clean removal, and it defeats the goal of removing the false claim.

### Alternative B: Remove only the visible text and keep the map link

* **Pros**: Smallest possible HTML edit and keeps a route affordance on the page.
* **Cons**: The OpenStreetMap query string still contains the full invalid address, so the page silently keeps publishing it in the URL.
* **Reason for Rejection**: The goal is to remove every copy of the invalid address, including the encoded one in the link.

### Alternative C: Add an "address coming soon" placeholder

* **Pros**: Gives visitors who need to visit a clear next step, and keeps the contact section looking complete.
* **Cons**: Adds a new string that must be removed when the real address arrives; it can become stale, and promising an update without a date is a credibility risk.
* **Reason for Rejection**: No replacement is ready and the owner wants the address simply removed, with no placeholder line.

### Alternative D: Add a city-level map link ("South Jakarta", no street)

* **Pros**: Preserves the wayfinding affordance without inventing a street address.
* **Cons**: Adds a new external destination to maintain and does not solve the core problem of a wrong address.
* **Reason for Rejection**: The accepted scope removes the address with no replacement route, so no new map link is added.

### Alternative E: Move location copy into a JavaScript data object

* **Pros**: One edit would update every display slot, removing the duplication that caused a copy to be missed.
* **Cons**: The site explicitly works without JavaScript; a JS-only source would leave no-JS visitors with no location text at all.
* **Reason for Rejection**: It breaks the site's no-JS-first fallback.

### Alternative F: Add a config or templating layer

* **Pros**: Makes location data authoritative and removes all manual synchronization.
* **Cons**: Adds build complexity to a single static page for a small content change.
* **Reason for Rejection**: Adds build complexity to a one-pager for a small content change. Duplication stays visible and is managed by the checklist and follow-up task, with the residual risk recorded in Risks & Mitigations.

### Alternative G: Leave the address as is

* **Pros**: No edits at all; no risk of introducing a layout regression.
* **Cons**: The site keeps publishing an address the company no longer uses, so the map link and footer still send visitors to an office the company does not occupy.
* **Reason for Rejection**: The site keeps giving wrong directions and keeps a false location claim on the page.

--------------------------------------------------------------------------------

## Detailed Implementation Plan

### Target Files to Create/Modify

#### 1. `index.html` (Modify)

* **Type / Scope**: The static HTML page. It is the only file that contains any copy of the address, and it carries six edit steps affecting seven elements.
* **Proposed Changes** (in document order):
  1. **Hero kicker**: remove the coordinate pair from the line that currently pairs coordinates with "JAKARTA SELATAN". Keep the `live-dot` span at `index.html:46` and the city label; the kicker text becomes "JAKARTA SELATAN".
  2. **Bento section**: delete the entire "TEMPAT KAMI BERADA" card — its wrapper, its label, the address paragraph, and the "Buka di peta" anchor together with its OpenStreetMap query URL. Do not leave an empty wrapper behind.
  3. **Contact section kicker**: change the `TEMUKAN KAMI` kicker at `index.html:176` to `HUBUNGI KAMI`.
  4. **Contact section heading**: remove the second line, which spells out the third floor, and its line-break element; replace the trailing comma with a period so the final heading is exactly `Jakarta Selatan.` Keep `id="stack-title"` so the section's `aria-labelledby` still resolves. The `.stack` element's `aria-label="Detail kontak perusahaan"` is unchanged because company name and working hours are still company contact details. Keep PERUSAHAAN and JAM KERJA in the section.
  5. **Contact cards**: delete the "ALAMAT" card and the "LANTAI" card. Keep "PERUSAHAAN" and "JAM KERJA".
  6. **Footer paragraph**: rewrite the footer paragraph so the final sentence is exactly `Konsultan untuk klien yang ingin langkah berikutnya yang jelas.` Remove the street-address clause entirely; do not leave a trailing "Jakarta Selatan." fragment.
* **Rationale**: These six edit steps remove every copy of the invalid address and floor, including the encoded one in the map URL, and make the surrounding copy match what the page actually offers.

#### 2. `styles.css` (Modify)

* **Type / Scope**: The page stylesheet. It holds the grid span that must absorb the removed card and the fixed stack height that must leave no large empty band around two cards.
* **Proposed Changes**:
  1. At the default breakpoint, widen the "live" card from a two-column span to a four-column span so it fills the row cell vacated by the removed card.
  2. In `@media (max-width:900px)` (`styles.css:219`), reduce the combined rule that currently styles both the "live" card and the removed card so it applies only to the "live" card, keeping its two-column span (full width in that grid).
  3. Remove the rules that exist only for the deleted card: its two direct style rules, the rule for its label, the rule for its paragraph, the map-link rule, and its entry in the narrow-screen rule. Keep the generic card-paragraph rule; the `.card--strategy` and `.card--operations` cards in `index.html` still use it.
  4. Remove the surface-2 custom property from the root variable list. The deleted card was its only consumer.
  5. Reduce the stack container height from 520px to 320px at the default breakpoint, and from 440px to 280px in `@media (max-width:560px)` (`styles.css:231`), not the ≤900px block. Do not change card dimensions or any animation rule.
* **Rationale**: Without the span change, the bento grid has a visible empty cell on desktop; without the height change, two cards sit in a container sized for four. Removing the dead rules and token prevents orphaned CSS from misleading the next editor.

#### 3. `app.js` (Not modified — listed explicitly to prevent accidental edits)

* **Type / Scope**: Animation and interaction script.
* **Proposed Changes**: None. The card fan derives its positions from the number of cards present, so two cards work without a code change. The magnetic handler in `app.js` attaches to `.magnetic` elements, including the deleted map link, and simply finds one fewer target.
* **Rationale**: Editing this file would add risk with no benefit; the brief explicitly rules out changes to the GSAP fan in `app.js`.

#### 4. Documentation and tracking files (Not modified by implementation)

* The brainstorm brief at `concepts_brief.md` (repository root) is an input to this design. Neither it nor this document is modified by the implementation. No documentation, schema, config, or test file in the repository is created or changed by the implementation.
* Record the follow-up task in the team's task tracker to reintroduce the valid address. It must (a) restore the deleted bento card, ALAMAT and LANTAI cards, their CSS rules and the `--surface-2` token, and revert the `.card--live` span and stack heights, then (b) insert the address at the six text locations; the hero kicker stays city-only. No repository file is created for it.

### Unified implementation sequence

**Phase 1 — content (steps 1–5):** after step 5, run the residual-string check; the page still renders with the old layout but no stale address.

1. Edit the hero kicker in `index.html` to keep only the city label and the `live-dot` span.
2. Delete the whole "TEMPAT KAMI BERADA" card, including its map link.
3. Change the contact-section kicker and heading; keep the heading identifier and replace the heading's trailing comma with a period.
4. Delete the "ALAMAT" and "LANTAI" cards.
5. Rewrite the footer sentence without the address clause.

**Phase 2 — layout (steps 6–8):** after step 8, run the width and accessibility checks; commit both phases atomically at step 12.

6. Widen the "live" card span and adjust the `@media (max-width:900px)` rule in `styles.css`.
7. Remove the dead card rules and the surface-2 token in `styles.css`.
8. Reduce the stack container heights in `styles.css`, editing the 440px rule at `styles.css:231`.

9. Search all three files for residual address strings and fix any hit.
10. Check the rendered page at 1200px, 900px, 680px and 560px, including reduced-motion mode.
11. Record the follow-up task for the valid address.
12. Commit all changes as one atomic commit so the change can be reverted with a single command.

### Verification Plan

* **Residual-string check**: search `index.html`, `styles.css`, and `app.js` for "Mampang", "73A", "Lantai 3", "lantai tiga", "Buka di peta", "openstreetmap.org", and the coordinate pair "6°13′S · 106°49′E". Expect zero matches in every file. The URL form is covered by "Mampang".
* **Layout check (manual)**: at roughly 1200px, 900px, 680px, and 560px widths, confirm the bento row has no empty trailing cell, the contact stack shows two centered cards without large empty bands, and the narrow-screen grid still fills its width. In reduced-motion mode, confirm the address text is absent; the two cards overlap at center by pre-existing design because the GSAP fan is skipped.
* **Accessibility check (manual)**: confirm the contact section's accessible label still resolves to the rewritten heading, and that no location label appears without content.
* **Runtime check (manual)**: confirm the browser console shows no script errors after the card and stack-card removals.
* **Build / unit tests**: none exist for this static site; verification is manual.
* **Rollback**: a single revert of the atomic commit restores all six address copies, the hero coordinates and the original layout.

--------------------------------------------------------------------------------

*Drafted with EGM*
