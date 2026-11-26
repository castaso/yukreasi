# Stage 8 — Intermediate Zoom Out Review

* **Target:** `docs/designs/remove-outdated-office-address.md` (full file, lines 1–205)
* **Standard:** `resources/document_standards/zoom-out-standard.md`
* **Baseline:** `zoom_out_report.md` (Stage 5)
* **GoldfishContext:** `index.html`, `styles.css`, `app.js`
* **Reviewer status:** `egm-zoom-out` completed (fresh session)

*Verification note added by the primary agent:* the reviewer reported that `concepts_brief.md` does not exist. A direct check confirms it exists at `D:\Repos\GitHub.com\castaso\yukreasi\concepts_brief.md` (10,413 bytes). The real defect is that the design cites it without a path and misidentifies its own path as the predecessor brief, as Stage 6 recorded.

## Headline

No Stage 5 finding was mitigated. Every line reference and quoted phrase in the Stage 5 report maps to identical text in the current file. The document is unchanged. As a Stage 8 gate check, that is a blocker: there is nothing to verify as resolved. The technical edits themselves are still accurate, so this is a design-quality gate failure, not a code blocker.

## Findings

### 🔴 Blocker — Stage 8 gate cannot pass: zero mitigations applied

**Scope:** whole file, lines 1–205.
**Discrepancy:** The BEFORE diagram still lists seven entries while "six copies" is repeated at lines 17, 25, 30, 97, 137, 177 and 201. The "Technical Plan (Architecture)" section still carries source line numbers, pixel values and animation math, restated three times. The 440→280px stack edit is still assigned to ≤900px. Verification still omits the coordinate string and still demands reduced-motion centering. No root documentation was added.
**Rationale:** Stage 8 exists to confirm the Zoom Out findings were addressed. None were. The document cannot clear the gate unchanged.
**Counter-argument:** If the parent only wanted an implementation recipe, the lack of changes is harmless. Under the Zoom Out Standard it is not sufficient.

### 🟡 Major — Inventory count still inconsistent (six vs seven)

**Scope:** lines 17, 25, 30, 71–78, 97, 137, 177, 196, 201. *(Stage 5 Finding 1 — still open)*
**Discrepancy:** The text says "six copies" / "six target locations." The BEFORE diagram enumerates seven: `index.html:46` (coordinates), `120`, `121`, `176`, `179`, `180`, `197`. Edit #1 removes the hero coordinates (lines 52, 149) but excludes them from the six. The residual-string check (line 196) has no pattern matching `6°13′S · 106°49′E`. The hero slot has no residual check and no owner in the follow-up.
**Rationale:** The checklist is the design's only completeness control, and it disagrees with its own inventory. Completeness falls back to human memory.
**Counter-argument:** "Six" plausibly means the six street/floor slots (120, 121, 176, 179, 180, 197), with coordinates a one-time precaution. Defensible, but never written down and contradicted by the diagram.

### 🟡 Major — "Technical Plan (Architecture)" is still an implementation script, restated three times

**Scope:** lines 42–98 and 141–192; the same six edits at 50–57, 148–155 and 181–185. *(Stage 5 Finding 2 — still open)*
**Discrepancy:** Exact source line numbers, pixel values (520→320, 440→280), exact selectors, and reverse-engineered animation math (`mid = 0.5`, ±48px) sit under a heading containing "(Architecture)". Renaming it to "Technical Plan (Architecture)" did not change the content.
**Rationale:** §3 requires high-level sections to cover architecture, interfaces and data flow. Line numbers and pixel values rot on the next unrelated edit and bury the one genuine architectural point: the site has no data layer and duplication is the accepted risk.
**Counter-argument:** For a small static change, concrete edits are more actionable than abstraction. That does not justify placing them under "Architecture" and repeating them three times.

### 🟡 Major — Manual mitigation is weak and the follow-up is structurally incoherent with the design

**Scope:** lines 17, 30, 95–97, 127–137, 174–177, 201. *(Stage 5 Finding 3 — still open; new dimension surfaced on stress-test)*
**Discrepancy:** The design admits one copy was nearly missed, keeps the duplication, and controls it with the miscounted checklist plus an unnamed "team's task tracker" (line 177). New problem: the follow-up says "insert the valid address at all six known locations" (lines 30, 177), but the design deletes the bento card, its CSS rules and the `--surface-2` token, changes the `card--live` span (lines 61, 63, 161–164), reduces the stack height (65, 165), deletes two stack cards (56, 153), and rewrites the kicker, heading and footer (54–57, 151–154). Re-inserting six text strings cannot restore those structures.
**Rationale:** The mitigation for the recurring defect is internally inconsistent with the change it is supposed to control. The documented future-address procedure cannot work; the team must either reverse-engineer every structural deletion or discard the procedure and revert the whole commit.
**Counter-argument:** Line 201 offers a single-commit revert, which would restore everything. The document never connects that to the follow-up; it explicitly frames the follow-up as a text insertion, which is misleading.

### 🟡 Major — Stack-height edit is assigned to a media query that does not contain the rule

**Scope:** lines 65, 162, 165; `styles.css` 211–221 and 225–233. *(Stage 5 Finding 4 — still open)*
**Discrepancy:** Line 65 says change `.stack` from 440px to 280px "at ≤900px"; line 165 says "in the narrow-screen media query," which the document itself defines as the ≤900px block (line 162). Source check confirms `.stack{height:440px}` exists only in `@media (max-width:560px)` at line 231; the 900px block has no `.stack` rule.
**Rationale:** Implemented literally, a 280px rule in the 900px block is overridden at mobile widths by the later 440px rule (equal specificity, later source order), so the reduction never takes effect on the narrowest screens.
**Counter-argument:** An implementer searching for the literal `440px` will find the 560px block and edit in place, neutralising the error. The document gives no other pointer.

### 🟡 Major — Verification asserts outcomes the plan does not establish

**Scope:** lines 29, 38, 194–201. *(Stage 5 Finding 5 — still open)*
**Discrepancy:** Deploy and cache-purge are excluded (38), no environment is named, the residual check omits the coordinate string (196), and the layout check asks for two centered cards "without large empty bands" and to "Repeat with reduced motion enabled" (197). In `app.js`, reduced motion makes `hasGSAP && !reduce` false (line 86), so the fan block (155–171) never runs; cards keep their static absolute placement and sit on top of each other.
**Rationale:** The plan claims a live-visitor outcome ("visitors are never sent to a closed office", line 11) but declines to verify publishing, and its visual check expects a result the code cannot produce in the mode being tested.
**Counter-argument:** The address text is removed from HTML regardless of motion mode, and static hosts often publish on commit. The overlap is pre-existing, not introduced here. The check is aspirational rather than a regression.

### 🟢 Nit — "Contact us" section still has no contact action

**Scope:** lines 54, 151; `index.html` 175–182. *(Stage 5 Finding 6 — still open)*
**Discrepancy:** The kicker changes to "HUBUNGI KAMI" while the section keeps only company name and working hours. Email CTAs live in the hero, nav and footer, not in this section.
**Rationale:** The new label promises a contact action the section does not provide.
**Counter-argument:** The section's `aria-label` is "Detail kontak perusahaan" and the page has several email CTAs, so grouping name and hours under "Contact us" is defensible.

### 🟢 Nit — Project alignment and predecessor artifacts cannot be verified from the document

**Scope:** lines 35–37, 97, 176. *(Stage 5 Finding 7 — still open)*
**Discrepancy:** No `README.md` or `context.md` exists in the repo, yet rejection of alternatives rests on claims like "the site explicitly works without JavaScript" and "the owner confirmed." Line 176 cites `concepts_brief.md` without a path and calls the current file its own "predecessor brief." The primary agent verified `concepts_brief.md` does exist at the project root, so the breadcrumb is incomplete rather than missing.
**Rationale:** §1 asks for alignment with root documentation; none exists, and the cited input has no path in the document.
**Counter-argument:** The source demonstrates the no-JS intent (`.js` guard at `index.html:12`, `gsap-live` gate at `app.js:10`), so alignment is inferable without a README.

### 🟢 Nit — Duplication accepted as a workaround, not a structural fix

**Scope:** lines 17, 95–97, 127–137. *(Stage 5 Finding 8 — still open)*
**Discrepancy:** The design admits a near-miss caused by duplication, then keeps duplication controlled by a manual checklist.
**Rationale:** A single authoritative location value rendered into static HTML at build time would make the future address a one-edit change with no copy able to be missed.
**Counter-argument:** No-JS-first is a genuine invariant and a build layer adds real complexity to a one-page site. The rejection is defensible; advisory only.

## Stage 5 disposition

| Stage 5 finding | Status |
|---|---|
| 1 — Address inventory miscounted (six vs seven) | Still open — unchanged |
| 2 — "Architecture" section is an implementation script | Still open — unchanged; minor heading reword only |
| 3 — Weak manual process / band-aid | Still open — unchanged, plus newly surfaced: follow-up is structurally incoherent with the deletions |
| 4 — Stack-height edit in wrong media query | Still open — unchanged |
| 5 — Verification overstates outcomes | Still open — unchanged |
| 6 — "Contact us" section with no contact action | Still open — unchanged |
| 7 — Project alignment unverifiable | Still open — unchanged, plus incomplete breadcrumb for `concepts_brief.md` |
| 8 — Duplication as workaround | Still open — unchanged |

**Resolved:** none.
**Still open:** all eight.
**Newly introduced by mitigation edits:** none — no edits were made.
**Newly surfaced by stress-testing:** the follow-up procedure (Stage 5 Finding 3 dimension); the incomplete `concepts_brief.md` reference (Stage 5 Finding 7 dimension).

## Still holds (not endorsement)

* Context sufficiency (§0) passes: objective and motivation are clear to a fresh reader.
* Root problem is addressed directly; layout work is a consequence, not scope creep.
* Leverage Existing (§4) passes: no new utilities or abstractions; config/templating/JS-data alternatives correctly rejected.
* No premature optimization or speculative feature in the solution.
* The technical edits were re-verified against all three files and remain accurate: the six street/floor slots, the grid census, the dead-CSS list, and the `app.js` no-change claim all match the source.

## Bottom line

The design still does not meet the Zoom Out bar. Its technical plan is sound, but as a high-level design it fails on altitude (weeds under "Architecture," threefold restatement), on an inconsistent inventory that undermines its own completeness guarantee, on a mitigation whose future-address procedure contradicts its structural deletions, and on verification that overstates what it checks. All Stage 5 findings remain open; Stage 8 should not be signed off on this version.
