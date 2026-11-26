# Stage 9 — Implementation Readiness Test

* **Target:** `docs/designs/remove-outdated-office-address.md`
* **Scope:** DetailedRange, lines 141–205
* **Standard:** `resources/document_standards/implementation-readiness-standard.md` for readiness and codebase-details; none assigned to style
* **GoldfishContext:** `index.html`, `styles.css`, `app.js`

## Reviewer status

* `egm-implementation-readiness`: completed (round 1)
* `egm-codebase-details`: completed (round 1)
* `egm-style`: completed (round 1; fresh session)

## Findings list

### 🔴 Blocker

**style-2-1 / readiness-1-2 — Stack-height instruction points to a breakpoint that has no such rule**
* **Affected scope:** lines 65, 162, 165; `styles.css` 211–221 and 225–233.
* **Discrepancy:** Lines 65 and 165 say to reduce `.stack` from 440px to 280px "at ≤900px" / "in the narrow-screen media query." Source check confirms `.stack{height:440px}` exists only in `@media (max-width:560px)` at `styles.css:231`; the ≤900px block has no `.stack` height rule. Line 162 already uses "narrow-screen media query" to mean the ≤900px rule at `styles.css:219`, so the term names two different targets.
* **Rationale:** An implementer following the text literally searches the wrong block or adds a 280px rule at tablet width while leaving the real 440px rule intact. The result is two cards in an oversized container — the defect the change is meant to fix. The Zero-Decision Rule is broken because the implementer must decide which breakpoint is meant.
* **Counter-argument:** `440px` occurs once in the file, so searching the value finds the right line; "narrow-screen" could loosely mean 560px. But line 65 states ≤900px explicitly, which is factually wrong.

### 🟡 Major

**readiness-1-1 / codebase-1-1 / style-2-5 — Line 151: kicker named by an English gloss, not its literal source string**
* **Affected scope:** line 151; `index.html:176`.
* **Discrepancy:** Step 3 says change the "Find us" label to `HUBUNGI KAMI`. The source contains `TEMUKAN KAMI`; "Find us" appears nowhere in the file. The Technical Plan (line 54) names the string correctly, so the detailed plan is the one that substituted a translation.
* **Rationale:** A literal search for "Find us" returns zero hits and forces the implementer to guess which element is meant. This is exactly the guessing the Zero-Decision Rule forbids. The codebase-details reviewer rated it a Nit because the section has one kicker and the target string is supplied; the other two rated it Major.
* **Counter-argument:** The parenthetical "('Contact us')" marks it as a gloss and the section has a single kicker, so context resolves it. Low practical risk, but the target string is still wrong.

**readiness-1-3 / codebase-1-3 / style-2-3 — Residual-string check does not cover the coordinate removal**
* **Affected scope:** lines 149, 181, 196.
* **Discrepancy:** Step 1 removes `6°13′S · 106°49′E` from the hero kicker. The verification search terms (line 196) — "Mampang", "73A", "Lantai 3", "lantai tiga", "Buka di peta", "openstreetmap.org", "Mampang%20" — match none of the coordinates, and the layout check (line 197) does not inspect the kicker text.
* **Rationale:** One of the plan's own edits has no corresponding check. If it is skipped, or the ` · ` separator is left behind, every stated verification still passes.
* **Counter-argument:** Coordinates are city-level and not the street address, so the stakes are lower; step 1 states the exact desired text. The gap is in verification coverage, not the edit instruction.

**readiness-1-4 / codebase-1-4 / style-2-2 — Input paths are self-referential and incomplete**
* **Affected scope:** line 176.
* **Discrepancy:** The plan calls `docs/designs/remove-outdated-office-address.md` "the predecessor brief" — that is this document's own path. It cites `concepts_brief.md` as a bare filename; the primary agent verified the file exists at the repository root (`D:\Repos\GitHub.com\castaso\yukreasi\concepts_brief.md`), not under `docs/designs/`.
* **Rationale:** A naive reader is told to treat the current document as a separate input and cannot locate the other one from the path given. Both paths resolve to real files in absolute terms, so no reference is missing; the breadcrumbs are wrong.
* **Counter-argument:** This sits in a "Not modified by implementation" note and no code edit depends on it. It is a documentation error, not an execution blocker.

**codebase-1-2 / style-2-4 — Line 152: heading end state does not follow from the stated edit**
* **Affected scope:** line 152; `index.html:176`.
* **Discrepancy:** The source is `<h2 id="stack-title">Jakarta Selatan,<br>lantai tiga.</h2>`. The step says remove the second line and its `<br>` and states the result is `Jakarta Selatan.` — with a period. Removing only the stated parts leaves `Jakarta Selatan,` with the original comma; the current period belongs to `tiga.`. The comma-to-period replacement is never spelled out. The readiness reviewer rated this a Nit because the exact target string is given.
* **Rationale:** Following the instruction literally produces a wrong final string. The heading is the section's accessible label (`aria-labelledby="stack-title"`), so its text is not cosmetic. This is a Zero-Decision break: operation and stated result disagree.
* **Counter-argument:** There is only one such heading and the exact target text is supplied, so a careful implementer will fix the punctuation. Functional risk is low.

**readiness-1-5 — Lines 179–192: no phasing or checkpoints**
* **Affected scope:** lines 179–192 (the unified implementation sequence).
* **Discrepancy:** The Implementation Readiness Standard requires the work to be partitioned into logical, incremental phases, each leaving the codebase stable, buildable and testable. The plan gives one flat 12-step sequence ending in a single atomic commit (step 12), with no intermediate checkpoint.
* **Rationale:** As written there is one phase, which does not meet the stated "must partition" requirement.
* **Counter-argument:** The change is a small static edit and the atomic commit leaves the tree stable at the end; multiple phases would be artificial. This is a formal compliance gap with low practical risk.

**style-2-6 — Line 65: the 280px value is unbacked for 170px cards**
* **Affected scope:** line 65; `styles.css:232`.
* **Discrepancy:** The rationale derives 320px from 150px-tall cards at the default breakpoint, but no derivation is given for 280px. At ≤560px the cards are 170px tall (`.stack-card{height:170px}`), so a two-card fan spans roughly 272px and a 280px container leaves about 8px total. The stated risk ("large empty bands") is the opposite of the actual risk (cramping).
* **Rationale:** A number is presented as derived when only the other number was derived. The claim needs a derivation or a flag for visual confirmation.
* **Counter-argument:** 280px still fits arithmetically, so this is not a blocker.

**style-2-7 — Line 197: the reduced-motion visual expectation cannot be met**
* **Affected scope:** line 197; `app.js:6, 86, 165`.
* **Discrepancy:** The check asks to confirm two centered cards and to repeat with reduced motion enabled. Card centering comes from GSAP transforms (`xPercent:-50, yPercent:-50` at `app.js:165`), which are skipped when `reduce` is true (`app.js:6, 86`). In that mode the cards keep their static absolute placement at `left:50%; top:50%` with no transform and overlap offset from center.
* **Rationale:** The plan schedules a check whose expected result the code cannot produce. It will fail or be judged against a wrong expectation.
* **Counter-argument:** The reduced-motion fallback is pre-existing and out of scope for this content change. But since the check is scheduled, its expected outcome must match the code.

**readiness-1-7 / style-2-8 — Line 177: the "six target locations" are never named and conflict with deleted structures**
* **Affected scope:** line 177; lines 71–78.
* **Discrepancy:** The step assigns a follow-up task naming "the six target locations" but lists none. The BEFORE diagram lists seven lines under a "6 copies" label. Three of the slots — the "TEMPAT KAMI BERADA" card and the ALAMAT and LANTAI cards — are deleted wholesale by this plan, so text cannot be reinserted there without recreating the elements.
* **Rationale:** The implementer cannot determine which entries the follow-up must contain, or how a future engineer restores structures this plan removes. The readiness reviewer rated it a Nit because it is an external tracker item, not part of this implementation.
* **Counter-argument:** The six address-copy lines are inferable (120, 121, 176, 179, 180, 197) and deferring a future task's detail is reasonable.

**readiness-1-8 — Line 154: footer rewrite described by meaning rather than final text**
* **Affected scope:** line 154; `index.html:197`.
* **Discrepancy:** The step says "rewrite the sentence so it ends after the clause about a clear next step" instead of giving the exact final string from the Technical Plan (line 57).
* **Rationale:** Zero-Decision prefers exact target text over interpretation, especially for non-English copy.
* **Counter-argument:** The cut point is unambiguous in the source and the step warns against leaving a trailing "Jakarta Selatan." fragment. Low risk.

### 🟢 Nit

**codebase-1-4 — Line 197 skips the 680px breakpoint.** `styles.css:223` changes `.stack-section` to one column at `max-width:680px`; the test matrix (1200/900/560px) omits it. 900px and 560px sit on either side of it, and the edits do not touch `stack-section` columns. Low risk.

**style nit — Line 196: `Mampang%20` is redundant.** It is already matched by "Mampang". Case-sensitivity is not specified, though all source instances are capitalized.

**style nit — Line 166: speculative claim.** "Prevents orphaned CSS from misleading the next editor" attaches no reader decision. State that it removes rules that no longer match the DOM, or drop the clause.

**style nit — Line 171: filler and subjective judgment.** "Simply finds one fewer target"; "Editing this file would add risk with no benefit." State the verified fact that no code path references the deleted selectors.

**style nit — Line 147: count mismatch.** "It carries all six edits" conflicts with six numbered steps where step 5 deletes two cards (seven changed elements). Say "six edit steps."

**style nit — Line 159: mechanism misstated.** "The fixed stack height that must fit two cards" — cards are absolutely positioned and transformed; the height controls empty space, not whether cards fit.

## Checked and found accurate (not findings)

* All six `index.html` edits match source: hero kicker (46), find card (118–122), stack kicker/heading/cards (176–181), footer (197); the map URL holds the encoded address and `card__link` is used only there.
* CSS facts hold: `.card--live` is `span 2` at default and shares `span 2` with `.card--find` at ≤900px; `.card--find` has two direct rules plus label, paragraph and map-link rules; generic `.card p` is still used by strategy/operations; `--surface-2` has no other consumer; stack heights are 520px and 440px.
* The `app.js` claim holds: the fan derives from `cards.length` and the deleted card's link is a `.magnetic` target; no change is needed.
* Residual-string expectations are achievable: none of the listed strings appear in `styles.css` or `app.js`.
* No build, config or test files exist, so "no unit tests" is correct.
* Each in-scope file is explicitly marked `Modify` or `Not modified` (lines 145, 157, 168, 174).

## Bottom line

The code edits are technically sound: the grid-span fix, dead-CSS list, token removal, stack heights and the "app.js unchanged" claim all match the source. The plan does not pass the Zero-Decision Rule cleanly. One Blocker (wrong breakpoint for the height edit) plus repeated Major issues around literal source strings, verification blind spots, input paths and the heading end state leave several decisions to the implementer. A competent engineer would land the change, but not without resolving ambiguities this plan should have removed.
