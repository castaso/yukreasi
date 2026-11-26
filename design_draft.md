# Remove Outdated Office Address

* **Author:** acer
* **Status:** Draft
* **Date:** 2026-11-26

--------------------------------------------------------------------------------

## Overview

PT. Yasa Utama Kreasi is a consultancy in South Jakarta. Its website currently prints a street address — Jl. Mampang Prapatan Raya No. 73A, Lantai 3 — that the company no longer occupies. A replacement address does not exist yet. This design removes every trace of the old address from the site now and adds no placeholder, so visitors are never sent to a closed office. The work touches three static files: `index.html`, `styles.css`, and `app.js`. It also fixes the layout gaps the removal creates, because the address sits inside layout-bearing elements, not just text.

## The Problem

The site publishes an address the company no longer uses. A visitor who follows the "Buka di peta" link, reads the footer, or looks at the contact cards is sent to the wrong place. That costs trust and can waste the visitor's time.

Removing the address is not a single text deletion. The address appears six times in two forms that defeat a plain search: the full street string, the same string encoded inside an OpenStreetMap URL, the spelled-out floor "lantai tiga" in a section heading, and three other copies. One copy was nearly missed during planning. A partial removal would leave a false claim on the page — for example, a heading that still says the office is on the third floor after the "LANTAI" card has been deleted.

The address also props up two layout elements. The "TEMPAT KAMI BERADA" tile fills a specific cell in a four-column grid; deleting it leaves an empty cell on desktop. Two of the four contact-stack cards are the address and the floor; deleting them leaves two cards inside a container sized for four. A text-only edit would leave a visibly broken page.

The business value is narrow but concrete: the site stops giving wrong directions and stays coherent while the company has no valid address to publish. Email remains the contact path.

## Goals

* Remove all six copies of the invalid street address and floor, including the encoded address in the map URL, so no stale location claim remains.
* Rewrite the affected copy — the section heading, its kicker, and the footer sentence — so the page reads cleanly after the removal and the section's accessible label keeps working.
* Keep the page visually coherent: close the desktop grid hole and resize the contact stack for two cards.
* Remove the CSS that becomes unused once the "TEMPAT KAMI BERADA" card is deleted.
* Verify across all three files, at desktop and mobile widths, that no address string survives and no layout regression is introduced.
* Record a follow-up so the valid address is added at all six known locations when it is ready.

## Non-Goals

* No new or placeholder address, and no "address coming soon" line. The existing email calls to action stay as the only contact route.
* No config, templating, or CMS layer for location copy. The site stays readable without JavaScript.
* No changes to the meta description, page title, hero sub, or footer "Jakarta Selatan" text — the owner confirmed the district is still accurate.
* No changes to `app.js`: the fan animation already computes from the card count, so two cards need no code change.
* No deploy or cache-purge work beyond manual verification. No deploy configuration was in scope.

--------------------------------------------------------------------------------

## Technical Plan (Architecture)

### Shape of the change

This is a static content edit with two layout consequences. There are no new components, no build step, no API changes, and no JavaScript changes. `index.html` carries every copy of the address; `styles.css` carries the two layout rules that need adjusting. `app.js` is read-only for this change because its fan animation derives from the number of cards present at runtime.

The removal is a set of direct edits, not generated values, because the site has no data layer and must render without JavaScript. After the edits, no string in the three files should contain "Mampang", "73A", "Lantai 3", "lantai tiga", "Buka di peta", or "openstreetmap.org".

### Content edits in `index.html`

1. **Hero kicker (line 46)** — drop the coordinate pair and keep the city label, so the line reads "JAKARTA SELATAN" only. The coordinates are a precise point and may pin the old office.
2. **"TEMPAT KAMI BERADA" card (lines 118–122)** — delete the whole card element, including its label, the address paragraph, and the "Buka di peta" anchor. Deleting only the visible text would leave a label with no content, and keeping the anchor would leave the encoded address in the URL.
3. **Stack kicker (line 175)** — change "TEMUKAN KAMI" to "HUBUNGI KAMI" so the label matches the remaining company-name and working-hours content.
4. **Stack heading (line 176)** — change "Jakarta Selatan,<br>lantai tiga." to "Jakarta Selatan." Keep `id="stack-title"` so the section's `aria-labelledby` still resolves, and remove the now-orphaned `<br>`.
5. **ALAMAT and LANTAI cards (lines 179–180)** — delete both stack-card elements. Keep PERUSAHAAN and JAM KERJA.
6. **Footer paragraph (line 197)** — rewrite the sentence to end after "yang jelas.", dropping the street address clause rather than cutting a substring that would leave a dangling "Jakarta Selatan."

### Layout consequences and fixes in `styles.css`

**Bento grid.** The grid is four columns wide with `grid-auto-flow:dense`; its six cards exactly fill a 4×3 layout. `card--find` occupies row three, columns three and four. Removing it leaves a trailing two-cell hole that `grid-auto-flow:dense` cannot backfill. Fix: make `card--live` span all four columns at the default breakpoint, and in the ≤900px breakpoint keep `card--live` at a two-column span. This fills the row on desktop without changing the two-column layout.

**Dead CSS.** With the card gone, these rules have no consumer: `.card--find` at line 115, the `.card--find` justification rule at 135, `.card--find>span` at 136, `.card--find p` at 137, `.card__link` at 138, and the `.card--find` entry in the ≤900px rule at 219. The `--surface-2` token at line 4 is used only by `.card--find`, so it can be removed as well. `.card p` at line 123 stays; the strategy and operations cards still use it.

**Contact stack.** Reduce `.stack` height from 520px to 320px at the default breakpoint and from 440px to 280px at ≤900px. With two cards, `app.js` computes `mid = 0.5` and rest positions of ±48px; each card is 150px tall, so 320px is enough to hold the fan without large empty bands. No JavaScript change is needed.

### Change flow

```text
BEFORE
  Hardcoded address (6 copies)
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

The site is explicitly no-JavaScript-first; moving the copy into a JS object would break that fallback. A config or templating layer would add build complexity to a one-page static site. The accepted trade-off is to keep the duplication visible and control it with the six-location checklist and the follow-up task, rather than abstract it now.

--------------------------------------------------------------------------------

## Alternatives Considered

### Alternative A: Keep the card but empty it

* **Pros**: Preserves the grid cell and the card's visual rhythm; no CSS rebalancing is needed.
* **Cons**: Leaves a "TEMPAT KAMI BERADA" ("Where we are") label with no address and no map link under it. A heading with no content reads as broken, and assistive technology announces a label with no value.
* **Reason for Rejection**: Rejected by author: a labeled card with no content is a worse outcome than a clean removal, and it defeats the goal of removing the false claim.

### Alternative B: Remove only the visible text and keep the map link

* **Pros**: Smallest possible HTML edit and keeps a route affordance on the page.
* **Cons**: The OpenStreetMap query string still contains the full invalid address, so the page silently keeps publishing it in the URL.
* **Reason for Rejection**: Rejected by author: the goal is to remove every copy of the invalid address, including the encoded one in the link.

### Alternative C: Add an "address coming soon" placeholder

* **Pros**: Gives visitors who need to visit a clear next step, and keeps the contact section looking complete.
* **Cons**: Adds a new string that must be removed when the real address arrives; it can become stale, and promising an update without a date is a credibility risk.
* **Reason for Rejection**: Rejected by author: no replacement is ready and the owner wants the address simply removed, with no placeholder line.

### Alternative D: Add a city-level map link ("South Jakarta", no street)

* **Pros**: Preserves the wayfinding affordance without inventing a street address.
* **Cons**: Adds a new external destination to maintain and does not solve the core problem of a wrong address.
* **Reason for Rejection**: Rejected by author: the accepted scope removes the address with no replacement route, so no new map link is added.

### Alternative E: Move location copy into a JavaScript data object

* **Pros**: One edit would update every display slot, removing the duplication that caused a copy to be missed.
* **Cons**: The site explicitly works without JavaScript; a JS-only source would leave no-JS visitors with no location text at all.
* **Reason for Rejection**: Rejected by author: it breaks the site's no-JS-first fallback.

### Alternative F: Add a config or templating layer

* **Pros**: Makes location data authoritative and removes all manual synchronization.
* **Cons**: Adds build complexity to a single static page for a small content change.
* **Reason for Rejection**: Rejected by author: speculative complexity for a static one-pager. Duplication stays visible and is managed by the six-location checklist and follow-up task.

--------------------------------------------------------------------------------

## Detailed Implementation Plan

### Target Files to Create/Modify

#### 1. `index.html` (Modify)

* **Type / Scope**: The static HTML page. It is the only file that contains any copy of the address, and it carries all six edits.
* **Proposed Changes** (in document order):
  1. **Hero kicker**: remove the coordinate pair from the line that currently pairs coordinates with "JAKARTA SELATAN". Keep the live indicator element and the city label. The result reads "JAKARTA SELATAN" only.
  2. **Bento section**: delete the entire "TEMPAT KAMI BERADA" card — its wrapper, its label, the address paragraph, and the "Buka di peta" anchor together with its OpenStreetMap query URL. Do not leave an empty wrapper behind.
  3. **Contact section kicker**: change the "Find us" label to "HUBUNGI KAMI" ("Contact us").
  4. **Contact section heading**: remove the second line, which spells out the third floor, and its line-break element. The final heading reads "Jakarta Selatan." Keep the element's identifier unchanged so the section's accessible-label association still resolves. Keep PERUSAHAAN and JAM KERJA in the section; leave the stack's existing accessible label as is, since company name and working hours are still company contact details.
  5. **Contact cards**: delete the "ALAMAT" card and the "LANTAI" card. Keep "PERUSAHAAN" and "JAM KERJA".
  6. **Footer paragraph**: rewrite the sentence so it ends after the clause about a clear next step. Remove the street-address clause entirely; do not leave a trailing "Jakarta Selatan." fragment.
* **Rationale**: These six edits remove every copy of the invalid address and floor, including the encoded one in the map URL, and make the surrounding copy match what the page actually offers.

#### 2. `styles.css` (Modify)

* **Type / Scope**: The page stylesheet. It holds the grid span that must absorb the removed card and the fixed stack height that must fit two cards.
* **Proposed Changes**:
  1. At the default breakpoint, widen the "live" card from a two-column span to a four-column span so it fills the row cell vacated by the removed card.
  2. In the narrow-screen media query, reduce the combined rule that currently styles both the "live" card and the removed card so it applies only to the "live" card, keeping its two-column span (full width in that grid).
  3. Remove the rules that exist only for the deleted card: its two direct style rules, the rule for its label, the rule for its paragraph, the map-link rule, and its entry in the narrow-screen rule. Keep the generic card-paragraph rule; the strategy and operations cards still use it.
  4. Remove the surface-2 custom property from the root variable list. The deleted card was its only consumer.
  5. Reduce the stack container height from 520px to 320px at the default breakpoint, and from 440px to 280px in the narrow-screen media query. Do not change card dimensions or any animation rule.
* **Rationale**: Without the span change, the bento grid has a visible empty cell on desktop; without the height change, two cards sit in a container sized for four. Removing the dead rules and token prevents orphaned CSS from misleading the next editor.

#### 3. `app.js` (Not modified — listed explicitly to prevent accidental edits)

* **Type / Scope**: Animation and interaction script.
* **Proposed Changes**: None. The card fan derives its positions from the number of cards present, so two cards work without a code change. The magnetic-element handler simply finds one fewer target.
* **Rationale**: Editing this file would add risk with no benefit; the brief explicitly rules out motion-engine changes.

#### 4. Documentation and tracking files (Not modified by implementation)

* The predecessor brief at `docs/designs/remove-outdated-office-address.md` and `concepts_brief.md` are inputs to this design, not implementation outputs. No documentation, schema, config, or test file in the repository is created or changed by the implementation.
* Record the follow-up task to insert the valid address in the team's task tracker, naming the six target locations. No repository file is created for it.

### Unified implementation sequence

1. Edit the hero kicker in `index.html` to keep only the city label.
2. Delete the whole "TEMPAT KAMI BERADA" card, including its map link.
3. Change the contact-section kicker and heading; keep the heading identifier.
4. Delete the "ALAMAT" and "LANTAI" cards.
5. Rewrite the footer sentence without the address clause.
6. Widen the "live" card span and adjust the narrow-screen rule in `styles.css`.
7. Remove the dead card rules and the surface-2 token in `styles.css`.
8. Reduce the stack container heights in `styles.css`.
9. Search all three files for residual address strings and fix any hit.
10. Check the rendered page at desktop, mid, and mobile widths, including reduced-motion mode.
11. Record the follow-up task for the valid address.
12. Commit all changes as one atomic commit so the change can be reverted with a single command.

### Verification Plan

* **Residual-string check**: search `index.html`, `styles.css`, and `app.js` for "Mampang", "73A", "Lantai 3", "lantai tiga", "Buka di peta", "openstreetmap.org", and the encoded form "Mampang%20". Expect zero matches in every file.
* **Layout check (manual)**: at roughly 1200px, 900px, and 560px widths, confirm the bento row has no empty trailing cell, the contact stack shows two centered cards without large empty bands, and the narrow-screen grid still fills its width. Repeat with reduced motion enabled.
* **Accessibility check (manual)**: confirm the contact section's accessible label still resolves to the rewritten heading, and that no location label appears without content.
* **Runtime check (manual)**: confirm the browser console shows no script errors after the card and stack-card removals.
* **Build / unit tests**: none exist for this static site; verification is manual.
* **Rollback**: a single revert of the atomic commit restores all six address copies and the original layout.
