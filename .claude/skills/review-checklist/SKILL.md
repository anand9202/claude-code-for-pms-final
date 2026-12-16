---
name: review-checklist
description: Reviews a Rook product brief or one-pager against a fixed checklist before it goes to a director or engineering. Use when the student says "review this brief", "run the review checklist", "check this brief" or names a brief file and asks if it is ready. Reports pass, flag or missing for each check with a quote, and never edits the brief.
---

# Review checklist

Review one brief (a `.md` or `.txt` one-pager, or an HTML one-pager) against the checks below. Read the brief only; if the student names no file, ask which one. Do not edit it.

Follow `CLAUDE.md` in the working folder: label claims, stay inside the folder, never commit on your own.

## The checks

For each, give **Pass**, **Flag** or **Missing**, with a short quote from the brief and, for Flag or Missing, one sentence on what to fix.

1. **Problem is stated with evidence.** A real problem, with a number or a source, not only a proposal.
2. **One owner.** A named role or team that owns the work. "Not yet staffed" is a Flag.
3. **Success measure has a number and a baseline.** "Fewer tickets" with no baseline is a Flag; "when it is zero" with no timeframe is a Flag.
4. **Scope is one thing.** Count the asks. Extras added with "and while we're at it" or "eventually" are a Flag; list them.
5. **Phasing is decided.** Open questions such as "how much ships together: TBD" are a Flag.
6. **Claims are labelled.** Each statement is marked established, hypothesis or not tested, with its source. Unlabelled numbers are a Flag.
7. **Options and trade-offs.** More than one way forward, each with what it costs. A single option is a Flag.
8. **Asks per person, with dates.** Each named person has what and by when. "The team" with no date is a Flag.
9. **Risks to other teams.** Does it change something another team relies on (for example Supply reads Dispatch's Responder Availability Record and must sign off on its shape)? Is that team named?
10. **Hard rule.** Nothing assumes Rook stores or can reconstruct a responder's legal identity. Anything touching responder records must cite Security Policy 4.1.
11. **Length and shape.** Fixed sections, at most 3 sentences each (a table counts as one), fits one A4 page.
12. **Ready or send back.** One line: ready to send, send back with the fixes, or not ready, and why.

## Output

A table: check number, name, result, quote, fix. Then a "Fix first" list of at most 3 items, ordered by what would stop a decision. Keep the whole report to one screen. Offer to save it as a file only if asked.
