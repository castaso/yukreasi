# Stage 7 — Critic Review

* **Target:** `docs/designs/remove-outdated-office-address.md`
* **Scope:** FeatureRange, lines 1–140
* **Standard:** `resources/document_standards/feature-spec-standard.md` for design and structural; none assigned to style
* **GoldfishContext:** `index.html`, `styles.css`, `app.js`

## Reviewer status

* `egm-design`: completed (round 1). Reviewer note: the `agents/design.md` path did not exist; the actual persona `design_critic.md` was read instead.
* `egm-structural`: completed (round 1)
* `egm-style`: completed (round 1)

## Findings list

### 🔴 Blocker

**design-1-1 / structural-1-2 — No Risks & Mitigations section**
* **Affected scope:** lines 1–140 as a whole; a Risks section would sit near lines 95–101.
* **Discrepancy:** The Feature Specification Standard's "Risks & Limits" block is mandatory: the spec must call out its constraints and identify failure modes, security implications, scalability limits, and mitigations. No such section exists. Non-Goals state boundaries and "Why no central data layer" (95–97) explains one trade-off, but neither names failure modes or mitigations.
* **Rationale:** The standard's core principle asks a fresh engineer to confirm all major risks and alternatives are addressed. Alternatives are addressed (101–137); risks are not. The failure modes are scattered in prose — encoded address in the map URL (112), the grid hole (61), partial removal (17) — but never consolidated into a risk register.
* **Counter-argument:** For a six-edit static change, real risk is close to zero, and the Verification Plan (194–201) includes a rollback. Neither satisfies the explicit "must"; rollback is recovery, not risk identification.
* **Recommendation:** Add a short Risks & Mitigations section inside the audited range that consolidates the existing failure modes and states mitigations and residual risk.

### 🟡 Major

**design-1-2 / structural-1-1 — All six rejection rationales violate the attribution rule**
* **Affected scope:** lines 107, 113, 119, 125, 131, 137.
* **Discrepancy:** Every alternative ends with "Rejected by author: …" and none links an issue, discussion, or PR. The standard says rejection rationales must not attribute a rejection to a maintainer without linking their issue, discussion, or PR.
* **Rationale:** A reader cannot verify who decided or why beyond the document's own assertion. The metadata names the author as "acer" (line 3) while the text uses "the author" and "the owner" (line 36), so the responsible actor is not consistent.
* **Counter-argument:** Each rationale contains a concrete trade-off in the same sentence (B: encoded URL still leaks the address; E: no-JS visitors lose location text). The substance the standard wants is present; only the personal attribution form is non-compliant.
* **Recommendation:** Drop the "Rejected by author" prefix or attach a link to the recorded decision.

**style-1-1 / design-1-3 / structural-1-3 — "Six copies" contradicts the seven-location diagram**
* **Affected scope:** lines 17, 25, 30, 48, 71–78, 97, 137.
* **Discrepancy:** The prose repeatedly says six address copies and builds a "six-location checklist" and follow-up on that number. The BEFORE diagram is labelled "Hardcoded address (6 copies)" but lists seven lines: 46, 120, 121, 176, 179, 180, 197. Edit #1 removes the hero coordinates (52), yet that slot is excluded from the six. The forbidden-string list at line 48 omits the coordinate string.
* **Rationale:** Line 17 admits one copy was nearly missed, then builds a follow-up checklist that again omits the awkward seventh item. When a valid address arrives the hero kicker will be skipped and the site will be inconsistent again.
* **Counter-argument:** "Six" can mean the six street/floor text copies, with coordinates treated as a separate precaution. That reading is defensible but never stated, and labelling a seven-item list "(6 copies)" is a flat factual error.
* **Recommendation:** Make the count and checklist seven, or state explicitly that coordinates are excluded and why.

**style-1-2 / design-1-4 — Verification omits the coordinates the plan removes**
* **Affected scope:** line 48 versus line 52; expanded check at line 196 (outside this scope) also omits it.
* **Discrepancy:** Line 52 requires dropping `6°13′S · 106°49′E` from the hero kicker, but neither forbidden-string list includes a coordinate token.
* **Rationale:** The residual-string check is the stated safety net for "no stale location claim remains" (25). A leftover coordinate pair passes it cleanly.
* **Counter-argument:** Coordinates are generic city data, so a leftover pair is low harm. Still, the plan classifies it as a location claim to remove and does not verify it.
* **Recommendation:** Add the coordinate string to the residual check.

**style-1-3 / structural-1-4 — Wrong breakpoint cited for the stack-height change**
* **Affected scope:** line 65; `styles.css` 211–221 and 225–233.
* **Discrepancy:** The design says reduce `.stack` height "from 440px to 280px at ≤900px." Source check confirms 440px exists only in `@media (max-width:560px)` at line 231; the ≤900px block contains no `.stack` height rule.
* **Rationale:** A naive implementer following line 65 edits the wrong media query, leaving the later 440px rule to win at phone widths. The goal of no large empty bands is then unverified on mobile.
* **Counter-argument:** The literal value 440px occurs once, so an implementer who searches for the number finds the right line. The text still names the wrong breakpoint and a reader who trusts it edits the wrong block.
* **Recommendation:** Change the reference to ≤560px.

**style-1-4 — Non-Goal conflicts with the footer plan**
* **Affected scope:** line 36 versus line 57.
* **Discrepancy:** Line 36 says no changes to footer "Jakarta Selatan" text; line 57 rewrites the footer paragraph by dropping "Jl. Mampang Prapatan Raya No. 73A, Lantai 3, Jakarta Selatan." There are two footer "Jakarta Selatan" strings, at `index.html:194` (footer top) and `:197` (paragraph); the Non-Goal does not say which.
* **Rationale:** An implementer trying to satisfy both can either preserve the address clause or remove it. The Non-Goal should name line 194 explicitly.
* **Counter-argument:** "Footer 'Jakarta Selatan' text" most naturally means the standalone footer-top label, which the plan does not touch. The conflict is then only apparent, but the wording leaves scope ambiguous.
* **Recommendation:** Name `index.html:194` in the Non-Goal.

### 🟢 Nit

**style-1-5 — "Two forms" is factually wrong and jargon-loaded** (line 17). The sentence lists at least three forms: literal string, percent-encoded URL, spelled-out floor. "Defeat a plain search" names no method. State the three forms and name the check.
**style-1-6 — Uncalibrated absolute claims** (lines 11, 15, 21, 26, 65). "Removes every trace", "visitors are never sent to a closed office", "costs trust", "narrow but concrete", "reads cleanly", "without large empty bands" are persuasion, not specification. Calibrate or drop.
**style-1-7 / design-1-8 — Narrative aside with no decision value** (lines 17, 129, and design N5 at line 17). "One copy was nearly missed during planning" invokes unstated history, names no copy, and changes no implementation step. Cite it or remove it.
**style-1-8 / design-1-7 — Speculative hedge on coordinates** (line 52, design N3). "May pin the old office" is unbacked; the coordinates are roughly central Jakarta, not the Mampang street address. Justify the removal or state it is generic city data.
**style-1-9 / structural-1-5 — Repeated attribution and inconsistent actor names** (lines 3, 36, 107–137). "Author", "owner", and "acer" are never identified as the same or different parties; "Rejected by author" repeats six times. State the decision-maker once.
**style-1-10 — Incomplete description of the hero kicker edit** (line 52). The line also contains a `live-dot` span that remains. Say the text becomes "JAKARTA SELATAN" and the dot stays.
**style-1-11 — Verification widths do not cover the edited breakpoints** (line 29). The plan changes rules at ≤900px and discusses a height that lives at ≤560px; neither is named in the verification goal. Name all three widths.
**design-1-5 — Wrong line reference for the stack kicker** (line 54). "Stack kicker (line 175)" — the kicker is at `index.html:176`; line 175 is the section opening tag.
**design-1-6 — "Touches three static files" contradicts "app.js not modified"** (line 11 versus lines 37, 46, 168). Line 11 names `app.js`; the same document says it is read-only. A fresh reader expects a JS edit.
**design-1-9 — Overstated no-JS-first claim** (lines 35, 95, 130). Without GSAP or under reduced motion, the two remaining stack cards overlap and one set of contact details is hidden. Pre-existing, but the spec uses the no-JS claim to reject Alternatives E and F, so the caveat belongs in the document.
**design-1-10 — No status-quo alternative** (lines 101–137). "Leave the address as is" is never evaluated — a minor completeness gap in the Alternatives Rule.
**structural-1-6 — Duplicated rationale in two sections** (lines 95–97 versus 127–137). The no-JS/config-layer argument appears twice, so a reader cannot tell which is canonical.

## No findings on

Heading hierarchy (H1 → H2 → H3, no skipped levels) and Markdown formatting (consistent bullets, bold labels, 80-dash rules, properly fenced `text` block at lines 69–93, no broken links or tables) passed the structural audit.
