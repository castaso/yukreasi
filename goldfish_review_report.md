# Goldfish Annotated Review Report

**Status:** resolved

**Target:** `docs/designs/remove-outdated-office-address.md` (full file; 220 lines after resolution)

## Resolution summary

Applied 13 PROPOSE FIX items in one batch to `docs/designs/remove-outdated-office-address.md`. Bypassed as required: 1 CONTEST (Issue 7c — the "missing `concepts_brief.md`" claim, disproved by the file at repository root), 1 ESCALATE (Issue 7b — unnamed task tracker, needs user input), and 2 DECLINE (Issue 3 — mode artifact; Issue 15 — subjective filler). Remaining unaddressed: the task-tracker name (Issue 7b). The user confirmed on 2026-11-26 that the accepted-trade-off wording for the `HUBUNGI KAMI` label is sufficient; no contact action will be added, and Issue 13 is closed. Post-resolution verification: 220 lines, balanced code fence, eight clean H2 sections, zero remaining "Rejected by author" / "predecessor brief" / "six-location" phrases, and the 560px breakpoint and coordinate tokens present.

## Prioritized Findings & AI Suggestions

### Issue 1 — Missing Risks & Mitigations section [`egm-design`, `egm-structural`] — Severity: Blocker
* **Affected Scope:** lines 1–140 (whole feature spec; a Risks section belongs near lines 95–101).
* **Discrepancy Description:** The Feature Specification Standard makes "Risks & Limits" mandatory. No dedicated section exists. Failure modes are scattered in prose — encoded address in the map URL (112), grid hole (61), partial removal (17) — but never collected with mitigations and residual risk.
* **Rationale:** A fresh engineer cannot find, in one place, what could go wrong and how it is contained. Non-Goals state boundaries and "Why no central data layer" gives one trade-off; neither is a risk register.
* ***AI Suggestion:*** PROPOSE FIX
* ***Justification:*** Valid. The standard's "must" is not satisfied by scattered narrative. The content already exists and only needs consolidating.
* ***Proposed Edit:***
  * Location: insert a new `## Risks & Mitigations` section between "Why no central data layer" (ends line 97) and `## Alternatives Considered` (line 101).
  * Change: add three short bullets: (1) *Incomplete removal* — the address exists as a literal string, a percent-encoded URL parameter and a spelled-out floor; mitigate with the residual-string check and the seven-location inventory (see Issue 4). (2) *Layout regression* — deleting a grid card and two stack cards leaves a trailing cell and an oversized container; mitigate with the span and height edits plus the width checks. (3) *Residual duplication* — location copy stays hardcoded in HTML; mitigate with the checklist and follow-up, and state plainly that omission on a future update will recreate the inconsistency.

### Issue 2 — Stack-height edit names the wrong breakpoint [`egm-zoom-out`, `egm-structural`, `egm-style`, `egm-implementation-readiness`] — Severity: Blocker
* **Affected Scope:** lines 65, 162, 165; `styles.css` 211–221 and 225–233.
* **Discrepancy Description:** Lines 65 and 165 assign the 440px→280px edit to the ≤900px query / "narrow-screen media query," but `.stack{height:440px}` exists only at `styles.css:231` inside `@media (max-width:560px)`. The ≤900px block has no `.stack` height rule. Line 162 already uses "narrow-screen" for the ≤900px rule at `styles.css:219`.
* **Rationale:** Implemented literally, the reduction never takes effect at phone widths — the exact defect the change exists to fix. Separately, 280px is presented as derived from 150px cards while the ≤560px cards are 170px tall, leaving roughly 8px of margin.
* ***AI Suggestion:*** PROPOSE FIX
* ***Justification:*** Valid and checkable against source. Four stages raised it; it is the only finding that can produce a wrong implementation.
* ***Proposed Edit:***
  * Location: line 65, and the stack-height step in lines 162–165.
  * Change: replace "from 440px to 280px at ≤900px" with "from 440px to 280px in `@media (max-width:560px)` (`styles.css:231`), where the 440px rule actually lives; do not add a rule to the ≤900px block." Replace the derivation sentence with: "At ≤560px the cards are 170px tall and the two-card fan spans about 272px, so 280px leaves little slack — confirm visually at 560px and raise the value if the cards crowd."

### Issue 3 — Gate status: no remediation between stages [`egm-zoom-out`] — Severity: Blocker
* **Affected Scope:** whole file; Stage 8 gate.
* **Discrepancy Description:** Consolidated mode ran all five stages without edits, so every Stage 5 finding was still open at Stage 8 and all reviewers read the same document.
* ***AI Suggestion:*** DECLINE
* ***Justification:*** Accurate observation, but a property of the chosen review mode, not a document defect. No standalone text edit resolves it; it is resolved by applying Issues 1–2 and 4–17 in this resolution pass. Recorded for the record only.

### Issue 4 — Address inventory and follow-up are inconsistent [`egm-zoom-out`, `egm-comprehension`, `egm-design`, `egm-structural`, `egm-style`, `egm-implementation-readiness`] — Severity: Major
* **Affected Scope:** lines 17, 25, 30, 48, 70–78, 97, 137, 177, 196, 201.
* **Discrepancy Description:** The prose says six copies and builds a "six-location checklist" and follow-up on that number, while the BEFORE diagram lists seven lines (`index.html:46, 120, 121, 176, 179, 180, 197`). The hero coordinate removal is excluded without explanation, and the follow-up names no locations. Three of the slots are cards this plan deletes, so inserting text cannot restore them.
* **Rationale:** The checklist is the only completeness control and it disagrees with its own inventory; the future-address procedure cannot work as written.
* ***AI Suggestion:*** PROPOSE FIX
* ***Justification:*** Valid. The distinction between street copies and coordinates is defensible but unstated; stating it removes the contradiction without changing the approved edits.
* ***Proposed Edit:***
  * Location: lines 17, 25, 30, the BEFORE diagram label at 71, line 177, and the verification list at 196.
  * Change: define the count once — "six street/floor copies at `index.html:120, 121, 176, 179, 180, 197`, plus one separate hero-coordinate pair at `index.html:46` that stays city-only." Change the diagram label from "Hardcoded address (6 copies)" to "Hardcoded location text (6 address copies + 1 coordinate pair)". Change the follow-up step to: "Record the follow-up task to reintroduce the valid address. It must (a) restore the deleted bento card, ALAMAT and LANTAI cards, their CSS rules and the `--surface-2` token, and revert the `.card--live` span and stack heights, then (b) insert the address at the six text locations; the hero kicker stays city-only." Add `6°13′S · 106°49′E` to the residual-string list at line 196.

### Issue 5 — Verification does not check everything the plan removes [`egm-zoom-out`, `egm-design`, `egm-style`, `egm-implementation-readiness`] — Severity: Major
* **Affected Scope:** lines 11, 29, 38, 194–201.
* **Discrepancy Description:** The residual check omits the coordinate string; the layout check expects two centered cards under reduced motion even though GSAP transforms are skipped then and the cards overlap; no environment or publishing assumption is named, yet the goal claims visitors are never sent to a closed office. The width matrix omits the 680px breakpoint.
* **Rationale:** A check that cannot detect a missed edit, and an expectation the code cannot produce, give false confidence.
* ***AI Suggestion:*** PROPOSE FIX
* ***Justification:*** Valid. The source confirms the reduced-motion path (`app.js:6, 86, 165`). Overlap is pre-existing and out of scope, but the scheduled check must match reality.
* ***Proposed Edit:***
  * Location: lines 29, 38, 196, 197, and the Overview claim at line 11.
  * Change: add the coordinate token from Issue 4. In line 197, replace "Repeat with reduced motion enabled" with "In reduced-motion mode, confirm the address text is absent; the two cards overlap at center by pre-existing design because the GSAP fan is skipped." In line 38, state: "Verification is on the working tree and any preview environment; production publishing is not part of this change." Calibrate line 11 to "the site no longer publishes the stale address text or map link." Add 680px to the width list in line 29 and line 190.

### Issue 6 — Implementation steps use glosses and implicit end states [`egm-comprehension`, `egm-codebase-details`, `egm-implementation-readiness`, `egm-style`] — Severity: Major
* **Affected Scope:** lines 52, 54, 55, 149, 151, 152, 153, 154.
* **Discrepancy Description:** Step 3 says change "Find us" but the source is `TEMUKAN KAMI` (`index.html:176`). Step 4 states a final heading of `Jakarta Selatan.` but removing the second line leaves `Jakarta Selatan,` — the comma-to-period change is unstated. The footer rewrite is by meaning, not exact text. Step 1 says keep "the live indicator element" without naming it. Step 5's "leave the accessible label as is" conflicts with rewriting the heading text.
* **Rationale:** Zero-Decision requires literal source strings and exact target strings; guessing is forbidden.
* ***AI Suggestion:*** PROPOSE FIX
* ***Justification:*** Valid and checkable against `index.html`. All target strings are available from source.
* ***Proposed Edit:***
  * Location: lines 52, 54, 55, 149, 151–154.
  * Change: line 52 — name the preserved element: "keep the `live-dot` span at `index.html:46`; the kicker text becomes `JAKARTA SELATAN`." Line 151 — replace "the 'Find us' label" with "the `TEMUKAN KAMI` kicker at `index.html:176`". Line 152 — add: "replace the trailing comma with a period; the final heading is exactly `Jakarta Selatan.`". Line 154 — state the exact final sentence: `Konsultan untuk klien yang ingin langkah berikutnya yang jelas.` Line 153 — replace "leave the stack's existing accessible label as is" with: "the section keeps `aria-labelledby=\"stack-title\"` pointing at the rewritten heading; the `.stack` element's `aria-label=\"Detail kontak perusahaan\"` is unchanged because company name and working hours remain contact details." Delete "may pin the old office" from line 52 (see Issue 14).

### Issue 7a — Documentation breadcrumbs, undefined terms and unverified alignment [`egm-comprehension`, `egm-zoom-out`, `egm-implementation-readiness`, `egm-style`] — Severity: Major
* **Affected Scope:** lines 35–37, 171, 172, 176, 177.
* **Discrepancy Description:** Line 176 calls the design file its own "predecessor brief" and cites `concepts_brief.md` without a path. Terms "magnetic-element handler", "motion-engine changes" and "strategy and operations cards" are never introduced; "owner" and "author" are not identified. The no-JS-first claim justifying Alternatives E and F has no root documentation.
* **Rationale:** A fresh reader cannot locate inputs or follow the argument. The source does show the intent (`.js` guard at `index.html:12`, `gsap-live` gate at `app.js:10`).
* ***AI Suggestion:*** PROPOSE FIX
* ***Justification:*** Valid. Fixes are textual and need no new design decision.
* ***Proposed Edit:***
  * Location: lines 35–37, 171, 172, 176.
  * Change: line 176 — replace with: "The brainstorm brief at `concepts_brief.md` (repository root) is an input to this design. Neither it nor this document is modified by the implementation." Define actors once near the metadata: "Author: acer. 'Owner' and 'author' in this document refer to the site owner who approved the scope." Line 171 — add: "the magnetic handler in `app.js` attaches to `.magnetic` elements, including the deleted map link." Line 172 — replace "motion-engine changes" with "changes to the GSAP fan in `app.js`". Lines 63/163 — name "the `.card--strategy` and `.card--operations` cards in `index.html`". Add to Non-Goals or Technical Plan: "Without GSAP the stack cards overlap at center; this is pre-existing and unchanged by this edit."

### Issue 7b — Task tracker is not named [`egm-comprehension`, `egm-implementation-readiness`] — Severity: Major
* **Affected Scope:** lines 177, 191.
* **Discrepancy Description:** The implementer is told to record a follow-up in "the team's task tracker," but no tracker, tool or location is named.
* **Rationale:** This is an explicit implementation step a new team member cannot carry out from the document or repository alone.
* ***AI Suggestion:*** ESCALATE
* ***Justification:*** Accurate critique, but the answer is outside every file a reviewer could read. Only the user knows which tracker the team uses. No document edit can supply it without inventing a fact.
* ***Proposed Edit:*** None pending user input. If the user supplies a tracker name, replace "the team's task tracker" in lines 177 and 191 with that name and a link or location.

### Issue 7c — "concepts_brief.md does not exist" claim [`egm-zoom-out`, `egm-style`] — Severity: Nit
* **Affected Scope:** Stage 8 and Stage 9 reports; design line 176.
* **Discrepancy Description:** Both reviewers reported that `concepts_brief.md` does not exist anywhere in the repository.
* **Rationale:** The primary agent verified the file exists at `D:\Repos\GitHub.com\castaso\yukreasi\concepts_brief.md` (10,413 bytes). The real defect is the missing path and self-reference, handled in Issue 7a.
* ***AI Suggestion:*** CONTEST
* ***Justification:*** Checkable evidence the reviewers could not see from the document: the file is present at the absolute path above. No edit is made for this claim; the breadcrumb edit in Issue 7a covers the genuine gap.

### Issue 8 — Alternatives rejections violate the attribution rule [`egm-design`, `egm-structural`, `egm-style`] — Severity: Major
* **Affected Scope:** lines 107, 113, 119, 125, 131, 137; plus lines 95–97 and 127–137.
* **Discrepancy Description:** All six alternatives end with "Rejected by author" and no linked issue, discussion or PR, which the standard forbids. No status-quo alternative is evaluated. The no-JS/config-layer rationale appears twice.
* **Rationale:** A reader cannot trace why each option lost beyond one person's assertion; the duplicated rationale has no canonical home.
* ***AI Suggestion:*** PROPOSE FIX
* ***Justification:*** Valid per the standard. The concrete trade-offs are already written in each "Cons" bullet, so dropping the attribution changes no decision.
* ***Proposed Edit:***
  * Location: the six "Reason for Rejection" lines and lines 95–97 / 127–137.
  * Change: replace each "Reason for Rejection: Rejected by author: [reason]" with "Reason for Rejection: [reason]" — keep the concrete trade-off, drop the personal attribution. Add an "Alternative G: Leave the address as is" entry with the trust and wrong-directions cost from the Problem section. Remove the duplicated no-JS/config-layer paragraph from lines 95–97, keeping the fuller version in Alternatives E and F, and leave a one-line pointer in Technical Plan.

### Issue 9 — "Architecture" section is an implementation script, restated three times [`egm-zoom-out`] — Severity: Major
* **Affected Scope:** lines 42–98 and 141–192; the same six edits at 50–57, 148–155 and 181–185.
* **Discrepancy Description:** A section titled "Technical Plan (Architecture)" carries exact source line numbers, pixel values, selectors and reverse-engineered animation math. The six edits appear three times.
* **Rationale:** Zoom-Out §3 requires high-level sections to cover architecture, interfaces and data flow. Line numbers and pixel values rot on the next edit and bury the one genuine architectural point: no data layer, duplication accepted.
* ***AI Suggestion:*** PROPOSE FIX
* ***Justification:*** Valid. For a small static change, concrete edits are useful — but they belong once, in DetailedRange.
* ***Proposed Edit:***
  * Location: lines 42–98 (rename and condense).
  * Change: rename the heading to "## Technical Plan" (drop "(Architecture)"). Replace the numbered content edits at 50–57 with a short paragraph: "All location copy is hardcoded in `index.html`; there is no data layer, build step or API. The change removes the stale strings and map link, closes the bento grid hole by widening the live card, resizes the contact stack for two cards, and removes CSS left with no consumer. `app.js` is unchanged because its fan reads the card count at runtime." Keep the "Why no central data layer" paragraph (as reduced by Issue 8). Keep all exact strings, selectors and pixel values in DetailedRange only.

### Issue 10 — Residual risk of the duplication workaround is not stated [`egm-zoom-out`] — Severity: Major
* **Affected Scope:** lines 17, 30, 95–97, 137, 177.
* **Discrepancy Description:** The design admits a copy was nearly missed, keeps the duplication, and treats a manual checklist as the fix; the tracker is unnamed (Issue 7b) and the checklist is miscounted (Issue 4).
* **Rationale:** YAGNI and no-JS-first justify rejecting a build layer. The defect is presenting the workaround as if the risk were solved.
* ***AI Suggestion:*** PROPOSE FIX
* ***Justification:*** Valid. No new architecture is needed; the residual risk only needs to be written down.
* ***Proposed Edit:***
  * Location: the paragraph added by Issue 1 (Risks & Mitigations), residual-risk bullet.
  * Change: state: "Residual risk: location copy stays duplicated across `index.html`, and the checklist plus follow-up are manual controls. When the valid address is added, all six text slots must be updated together. A missed slot will put the site back into an inconsistent state; acceptance of this risk is deliberate because a build or data layer would add machinery to a one-page static site that must render without JavaScript."

### Issue 11 — Footer Non-Goal conflicts with the footer plan [`egm-style`] — Severity: Major
* **Affected Scope:** line 36 versus line 57.
* **Discrepancy Description:** Line 36 says no changes to footer "Jakarta Selatan" text, while line 57 rewrites the footer paragraph containing "Jakarta Selatan." Two such strings exist (`index.html:194` footer-top label and `:197` paragraph).
* **Rationale:** An implementer satisfying both statements cannot tell which to preserve.
* ***AI Suggestion:*** PROPOSE FIX
* ***Justification:*** Valid; a one-line clarification removes the conflict without changing scope.
* ***Proposed Edit:***
  * Location: line 36.
  * Change: replace "footer 'Jakarta Selatan' text" with "the footer-top label `JAKARTA SELATAN, INDONESIA` at `index.html:194` (the address clause in the footer paragraph at `index.html:197` is removed by the plan below)."

### Issue 12 — No phases or checkpoints in the implementation sequence [`egm-implementation-readiness`] — Severity: Major
* **Affected Scope:** lines 179–192.
* **Discrepancy Description:** The standard requires incremental phases, each leaving a stable state. The plan is one flat 12-step sequence ending in a single atomic commit.
* **Rationale:** Formal requirement; multiple phases are artificial for this small change but a named checkpoint satisfies it.
* ***AI Suggestion:*** PROPOSE FIX
* ***Justification:*** Valid per the standard; no behavior change.
* ***Proposed Edit:***
  * Location: lines 179–192.
  * Change: insert two phase headers without reordering steps: "**Phase 1 — content (steps 1–5):** after step 5, run the residual-string check; the page still renders with the old layout but no stale address." and "**Phase 2 — layout (steps 6–8):** after step 8, run the width and accessibility checks; commit both phases atomically at step 12."

### Issue 13 — "Contact us" section has no contact action [`egm-zoom-out`] — Severity: Major
* **Affected Scope:** lines 54, 151; `index.html` 175–182.
* **Discrepancy Description:** The kicker becomes `HUBUNGI KAMI` while the section retains only company name and working hours; email CTAs live in the hero, nav and footer.
* **Rationale:** The label promises an action the section does not provide.
* ***AI Suggestion:*** PROPOSE FIX
* ***Justification:*** Valid, but the rename was a user-approved decision and adding an action would expand scope. The fix is to record the accepted rationale, not change the label.
* ***Proposed Edit:***
  * Location: immediately after line 55 or in Risks & Mitigations.
  * Change: add: "Accepted trade-off: `HUBUNGI KAMI` labels company contact details; the section's `aria-label` is `Detail kontak perusahaan` and the page's email calls to action remain in the hero, navigation and footer. No new contact action is added in this change."

### Issue 14 — Unbacked and imprecise language [`egm-style`] — Severity: Nit
* **Affected Scope:** lines 11, 15, 17, 21, 26, 52.
* **Discrepancy Description:** "Removes every trace", "visitors are never sent to a closed office", "costs trust", "narrow but concrete", "reads cleanly", "two forms" (three are listed), "may pin the old office".
* **Rationale:** Persuasion and unbacked hedges in a document whose standard is precision.
* ***AI Suggestion:*** PROPOSE FIX
* ***Justification:*** Cheap factual corrections; worth doing where a claim drives a code edit or a count.
* ***Proposed Edit:***
  * Location: lines 11, 15, 17, 21, 26, 52.
  * Change: line 17 — "appears six times in two forms" → "as six street/floor copies in three forms: a literal string, a percent-encoded URL parameter, and a spelled-out floor name." Line 52 — delete "The coordinates are a precise point and may pin the old office"; say the pair is removed to match the city-only framing. Line 11 — "removes every trace" → "removes the stale address text and map link"; calibrate the visitor claim per Issue 5. Line 15 — "That costs trust and can waste the visitor's time" → "Following the map link or footer address would send a visitor to an office the company no longer occupies." Lines 21 and 26 — drop "but concrete" and replace "reads cleanly" with the exact rewrites at lines 54–57.

### Issue 15 — Subjective filler and planning history [`egm-style`] — Severity: Nit
* **Affected Scope:** lines 17, 129, 166, 171.
* **Discrepancy Description:** "One copy was nearly missed during planning", "speculative complexity", "misleading the next editor", "simply finds one fewer target", "Editing this file would add risk with no benefit".
* **Rationale:** These record authoring history or judgment, not reader decisions.
* ***AI Suggestion:*** DECLINE
* ***Justification:*** Nits with no concrete decision attached. The near-miss is real context but the risk it illustrates is now stated in Issue 10; the remaining phrases are style only. No edit.

### Issue 16 — Reference, count and breakpoint precision [`egm-style`, `egm-codebase-details`] — Severity: Nit
* **Affected Scope:** lines 11, 147, 161, 165, 190, 196.
* **Discrepancy Description:** The stack kicker is cited as line 175 but is at `index.html:176`; line 11 says the change touches `app.js` while the document says it is unmodified; "carries all six edits" conflicts with seven changed elements; the width matrix omits 680px; `Mampang%20` is redundant against `Mampang`; the stack height is described as making cards "fit" when the height controls empty space.
* **Rationale:** Precision failures in a document that claims precision as its standard; all are cheap to correct.
* ***AI Suggestion:*** PROPOSE FIX
* ***Justification:*** Valid, low-risk factual corrections. Worth fixing because line numbers and counts drive the checklist.
* ***Proposed Edit:***
  * Location: lines 11, 54 (already corrected by Issue 6), 147, 159, 165, 190, 196.
  * Change: line 11 — "touches three static files: `index.html`, `styles.css`, and `app.js`" → "edits two static files, `index.html` and `styles.css`; `app.js` is verified unchanged." Line 147 — "carries all six edits" → "carries six edit steps affecting seven elements." Line 159 — "the fixed stack height that must fit two cards" → "the fixed stack height that must leave no large empty band around two cards." Line 190/29 — add 680px. Line 196 — remove the redundant `Mampang%20` term, or keep it only as a note that the URL form is also covered by `Mampang`.
