# Stage 6 — Comprehension Test

* **Target:** `docs/designs/remove-outdated-office-address.md`
* **Scope:** feature spec (lines 1–140) and detailed implementation (lines 141–205)
* **Reviewer status:** `egm-comprehension` completed
* **Document standard:** none (self-containment test, not a detail audit)

## What this proposes

This design removes a company's outdated street address from its one-page static website. It calls for six text edits in `index.html`: dropping map coordinates from the hero label, deleting a "TEMPAT KAMI BERADA" card that contains a map link, renaming a section label, shortening a heading that names the third floor, removing two "ALAMAT" and "LANTAI" cards, and rewriting the footer sentence. Because two deletions leave visual gaps, it also changes `styles.css` to widen a neighbouring card, shrink a fixed-height card container, and delete CSS used only by the removed card. `app.js` is left untouched. A follow-up task is to be recorded so the real address can be added later when one exists.

## How the existing system works, per this document

The site is a single static HTML page that renders with no JavaScript and has no build step or data layer; all copy, including the address, is hardcoded in `index.html`. The address appears several times: as a full street string, inside an OpenStreetMap URL used by a "Buka di peta" link, and as the spelled-out floor in a heading. `styles.css` lays the main cards out in a four-column grid and gives the contact section a fixed height sized for four cards. `app.js` draws a fan of cards whose positions are calculated from how many cards exist at runtime, and a magnetic-element handler attaches to certain elements.

## Findings

**1**
- Severity: Major
- Affected Scope: "six copies", "six known locations", "six-location checklist", "six target locations" (lines 17, 25, 30, 70–78, 97, 137, 177, 201)
- Discrepancy Description & Rationale: The document never enumerates which six locations it means. It repeatedly asserts "six copies" and asks the implementer to name "the six target locations" for the follow-up, but its own BEFORE diagram (lines 70–78) lists seven line-numbered sites (46, 120, 121, 176, 179, 180, 197), and the six content edits (lines 52–57) are a third grouping that includes a label rename and merges two cards into one step. A reader with no history cannot produce the promised checklist or the follow-up list without guessing which grouping is authoritative.

**2**
- Severity: Major
- Affected Scope: line 176 (and "the brief" at line 172)
- Discrepancy Description & Rationale: The text says "the predecessor brief at `docs/designs/remove-outdated-office-address.md`" is an input to this design, but that is this file's own path. It also cites `concepts_brief.md` with no path or location. A new reader cannot tell whether they are reading the brief or the design, cannot locate the cited inputs, and cannot know which "brief" is said to rule out motion-engine changes at line 172.

**3**
- Severity: Major
- Affected Scope: line 149, "live indicator element"
- Discrepancy Description & Rationale: The first implementation step says to keep "the live indicator element" but never says which element that is, where it sits, or what it does, and gives no line number as the other steps do. A reader cannot reliably identify what must be preserved.

**4**
- Severity: Major
- Affected Scope: line 152, "leave the stack's existing accessible label as is"; line 198 accessibility check
- Discrepancy Description & Rationale: The same paragraph says the heading text is rewritten and that the heading id is what the `aria-labelledby` association resolves to, then says to leave the accessible label as is. The verification step says the label must "still resolve to the rewritten heading." A reader cannot tell whether the label is the heading text (which changes), the kicker (also renamed), or the id association (which stays), so the instruction and the check do not line up.

**5**
- Severity: Major
- Affected Scope: lines 177 and 191, "the team's task tracker"
- Discrepancy Description & Rationale: The implementer is told to record a follow-up in "the team's task tracker," but no tracker, tool, or location is named and nothing is said about access. This is an explicit implementation step a new team member cannot carry out from the document alone.

**6**
- Severity: Nit
- Affected Scope: line 171 "magnetic-element handler"; line 172 "motion-engine changes"
- Discrepancy Description & Rationale: `app.js` behaviour is described using project-specific names that are never defined. The reader is told a handler "finds one fewer target" and that "motion-engine changes" are ruled out, without learning what either system is.

**7**
- Severity: Nit
- Affected Scope: lines 63 and 163, "strategy and operations cards"
- Discrepancy Description & Rationale: These card names are used to justify keeping a CSS rule but are never introduced anywhere in the document. A reader cannot confirm they exist or understand why they matter.

**8**
- Severity: Nit
- Affected Scope: lines 36 and 119 "the owner"; line 107 "Rejected by author"
- Discrepancy Description & Rationale: "The owner" and "the author" are treated as known decision-makers without being identified. A reader cannot tell who approved the scope decisions or where those decisions are recorded.

**9**
- Severity: Nit
- Affected Scope: line 54 versus line 151, kicker source text
- Discrepancy Description & Rationale: The original label for the same edit is given as "TEMUKAN KAMI" in one place and "Find us" in another. A reader cannot tell which string is actually present in the page.

**10**
- Severity: Nit
- Affected Scope: line 17, "One copy was nearly missed during planning"
- Discrepancy Description & Rationale: This invokes an unstated planning history and does not say which copy was missed or what risk remains. A reader without that history cannot use the statement to verify that nothing is left behind.

**11**
- Severity: Nit
- Affected Scope: line 48 versus line 196, residual-string lists
- Discrepancy Description & Rationale: The earlier list of forbidden strings has six entries, while the verification plan has seven because it adds the encoded form "Mampang%20". A reader cannot tell whether that encoded form is required in both checks.
