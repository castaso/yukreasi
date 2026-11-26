# Stage 5 — Initial Zoom Out Review

* **Target:** `docs/designs/remove-outdated-office-address.md`
* **Standard:** `resources/document_standards/zoom-out-standard.md`
* **Scope:** full file (lines 1–205)
* **GoldfishContext:** none requested; selected reading list was `index.html`, `styles.css`, `app.js`

## Reviewer status

* `egm-zoom-out`: completed
* `egm-inventive-catalyst`: completed

## Findings

### 🟡 Major — Address inventory is miscounted, and the control mechanism inherits the error

**Sources:** zoom-out (Finding 1), inventive-catalyst (Major 1)
**Scope:** lines 17, 25, 30, 48, 72–78, 97, 137, 177, 196
**Discrepancy:** The design repeatedly says "six copies" and builds its "six-location checklist" and follow-up around that number. Its own BEFORE diagram is labelled "Hardcoded address (6 copies)" but lists seven entries: `index.html:46` (coordinates), `120`, `121`, `176`, `179`, `180`, `197`. Edit #1 removes the hero coordinates (lines 52, 149), yet that slot is excluded from the six without the distinction being stated. The residual-string check searches seven patterns but does not include the coordinate string itself.
**Rationale:** The near-miss quoted at line 17 is the exact failure the checklist is meant to prevent, but the checklist is inconsistent. When the valid address arrives, the hero slot is absent from the tracker, so completeness falls back to human memory.
**Counter-argument:** "Six" can plausibly mean the six street/floor text copies, with the coordinates treated as a one-time precaution rather than a future address slot. That reading is defensible but never written down, and the coordinates are not clearly the old office's point anyway, so whether they count as a copy is unresolved.

### 🟡 Major — The "Architecture" section is a line-by-line implementation script

**Source:** zoom-out (Finding 2)
**Scope:** lines 42–98 and 141–192
**Discrepancy:** A section titled "Architecture" carries exact source line numbers, exact pixel values (520→320, 440→280), exact CSS selectors, and reverse-engineered animation math (`mid = 0.5`, rest ±48px). The same six edits are restated three times (lines 50–57, 148–155, 181–185).
**Rationale:** The Zoom-Out Standard §3 requires high-level sections to focus on architecture, interfaces, and data flow, not code-level detail. Line numbers and pixel values rot on the next unrelated edit and give false precision to judgment calls. The detail buries the one genuine architectural point: the site has no data layer and duplication is the accepted risk.
**Counter-argument:** For a small static-site change, concrete edits are more actionable than abstract architecture, and the detail is at least contained in a "Technical Plan" section. That does not excuse placing it under a heading called "Architecture."

### 🟡 Major — The recurring defect is mitigated by a manual process that is itself weak

**Sources:** zoom-out (Finding 3), inventive-catalyst (Major 3 in part)
**Scope:** lines 17, 30, 95–97, 137, 177
**Discrepancy:** The design admits one copy was nearly missed, then keeps the duplication and relies on the miscounted checklist plus a follow-up recorded in an unnamed external tracker with no repository artifact.
**Rationale:** The checklist is the proposed mitigation and it is inconsistent; the tracker is never named. Completeness again depends on a human noticing every slot. This is a process band-aid over a recurring duplication defect, presented as if solved.
**Counter-argument:** YAGNI and the no-JS-first constraint genuinely argue against a config or templating layer for a one-page static site; rejecting Alternatives E and F is correct. The fault is not the decision but the failure to state the residual risk plainly.

### 🟡 Major — Stack-height edit is assigned to a media query that does not contain the rule

**Source:** inventive-catalyst (Major 2)
**Scope:** lines 65, 165; `styles.css` 211–221 and 225–233
**Discrepancy:** The design says change `.stack` from 440px to 280px "at ≤900px" / "in the narrow-screen media query," and elsewhere uses "narrow-screen media query" to mean the ≤900px block (lines 61, 162). Verification against `styles.css` confirms `.stack{height:440px}` exists only in `@media (max-width:560px)` at line 231; there is no `.stack` height rule in the 900px block.
**Rationale:** Implemented as written, a 280px rule placed in the 900px block is overridden at mobile widths by the later 440px rule (equal specificity, later source order), so the intended reduction never takes effect. Even correctly placed, 280px barely fits two 170px cards at ±48px once rotation is counted.
**Counter-argument:** An implementer searching for the literal `440px` will find it in the 560px block and edit in place, neutralising the error. The risk exists only if the breakpoint label is followed literally.

### 🟡 Major — Verification asserts outcomes the plan does not establish

**Sources:** zoom-out (Finding 4), inventive-catalyst (Major 3)
**Scope:** lines 29, 38, 194–201, 65
**Discrepancy:** The stated value is that visitors are never sent to a closed office, but deploy and cache-purge work is excluded and verification is manual with no named environment. The residual-string check omits the coordinate string even though coordinates are removed as a location claim. The layout check asks for two distinct centered cards with reduced motion enabled; without GSAP the fan block in `app.js` never runs and both cards sit on top of each other at center. The overlap is pre-existing, not introduced here, but the plan implies a result the code does not produce.
**Rationale:** A check that cannot detect the coordinate remnant, and a visual expectation impossible in a mode being tested, create false confidence about a live-visitor outcome the plan declines to verify.
**Counter-argument:** Static hosts commonly publish on commit and may purge automatically; the address text is removed from HTML regardless of motion mode, so the primary goal is still verifiable. These are assumptions, not stated or verified facts.

### 🟢 Nit — "Contact us" section with no contact action

**Sources:** zoom-out (Finding 5), inventive-catalyst (Nit 2)
**Scope:** lines 54, 151; `index.html` 175–182
**Discrepancy:** The kicker is renamed to "HUBUNGI KAMI" while the section is reduced to company name and working hours; the email CTA lives in the hero, nav, and footer, not in this section.
**Rationale:** The new label promises a contact action the section does not provide, weakening the stated coherence goal.
**Counter-argument:** The page already has several email CTAs and the section's `aria-label` is "Detail kontak perusahaan", so grouping name and hours under "Contact us" is defensible.

### 🟢 Nit — Project alignment cannot be verified from root documentation

**Source:** zoom-out (Finding 6)
**Scope:** lines 35–37, 97; repository root
**Discrepancy:** There is no `README.md` or `context.md` in the repository, yet the design's rejection of alternatives rests on assertions such as "the site explicitly works without JavaScript" and "the owner confirmed."
**Rationale:** The Zoom-Out Standard §1 asks for alignment with root documentation; none exists, so there is no recorded source of truth for the no-JS-first philosophy.
**Counter-argument:** The source itself demonstrates the intent (`.js` class guard in `index.html:12`, `gsap-live` gate in `app.js:10`), so alignment is inferable without a README.

### 🟢 Nit — Duplication accepted as a trade-off is a workaround, not a structural fix

**Source:** inventive-catalyst (Nit 1)
**Scope:** lines 17, 95–97, 127–137
**Discrepancy:** The design admits a near-miss caused by duplication, then accepts duplication controlled by a manual checklist.
**Rationale:** The ideal final result is one authoritative location value rendered into static HTML at build time, making the future address a single edit with no copy able to be missed; runtime could remain no-JS.
**Secondary liabilities:** Build tooling and a new "must rebuild" failure mode; for a one-time removal with no replacement address this is speculative.
**Counter-argument:** No-JS-first is a genuine invariant and a build layer adds real complexity to a one-page site. The rejection is defensible; advisory only.

## What the design gets right (not endorsement)

* The root problem is addressed directly; layout fixes are treated as consequences rather than separate features.
* Source claims verified true: `--surface-2` (`styles.css:4`) is used only by `.card--find` (`:115`); `.card__link` (`:138`) appears only in the map link; the 4×3 grid census and the two-card fan math match `app.js:156–171`; no `app.js` change is needed.
* No new utilities or abstractions are proposed, so nothing is reinvented.

## Bottom line

The technical edits are accurate and minimal, but the document does not meet the Zoom-Out bar on altitude (weeds under "Architecture"), on an inconsistent inventory that undermines its own completeness guarantee, and on a verification plan that overstates what it checks. These are design-quality defects rather than implementation blockers for the edits themselves.
