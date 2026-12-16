---
name: idea-to-artifact
description: Takes a PM idea or problem from first question to finished artifacts through fixed gates - interview, data, ranked hypotheses, panel review, decision brief, model and visuals, clickable prototype. Use when the student says "idea to artifact", "take this from idea to prototype", "run the full workflow", or describes a product problem and wants a data-backed recommendation plus a prototype. Not for one-off questions or a single chart.
---

# Idea to artifact

A repeatable path from a rough idea to a decision brief and prototype, built from what worked in Modules 1-5. Works on any PM problem.

## Ground rules (read first)

1. **Read `CLAUDE.md` in the working folder before anything else and defer to it.** Its rules beat this file: what you may read or write, what is fictional or private, hard product rules, output preferences, vocabulary. If a gate would break one, say so and adapt.
2. **Never commit or push on your own.** Saving happens only when the student says "save my work"; merging only when they say "merge it into main".
3. **Label every claim**: *established* (from data, with the source), *hypothesis*, or *not tested*. If a result contradicts something said or saved earlier, say so plainly and fix the saved note.
4. **Checkpoints, skippable.** At the end of each gate give a summary of at most 5 lines and ask "go on, change something, or skip?". Never start the next gate without an answer. If the student skips a gate, note it in the context file so later artifacts show it as skipped.
5. **Stay inside the folder.** Write only to the working folder. Keep scratch files in the scratchpad.
6. Role-play (personas, panels) is always labelled "role-play, not the real people".

## Context file

Keep `idea-context.md` in the working folder. After each gate, append: gate name, what was decided, sources, open questions, skipped or not. Read it before every gate so nothing is asked twice. Ask before replacing an existing one.

## Gate 0: Interview

Ask in rounds of up to four questions with choices (use AskUserQuestion), most decision-changing first. Do not start work until you are about 95% confident. Cover:
- the idea or problem, and what has changed;
- audience for the final artifacts, purpose and tone;
- the decision to be made, who makes it, by when;
- success measure ("resolved" means what number);
- known opinions or starting view (to be tested, not a finding);
- data sources available and any that are off limits;
- constraints: people to tell first, things not to propose;
- which later gates to run, and any extras (video, prompts log).

**Stop rule:** if something critical is missing (no decision owner, no success measure, no data or no way to get it), do not carry on. Say what is missing, why it matters and the exact questions to answer first, then wait.

Finish with one paragraph of context and get approval.

## Gate 1: Data

Ask which sources to use (database, wiki, code, files, interviews). Read only those. For each finding record the number, the source and the label. Set a baseline and a method (before and after, windows, what the data cannot see). Note data gaps and who could fill them. Check the order of events, not only correlation. Output: a short findings list and a gaps list; build visuals with the `dataviz` skill when asked.

## Gate 2: Hypothesis stack

Write ranked hypotheses in groups (causes, side issues, process gaps). Each has: for and against evidence, a label, what would prove it wrong, and confidence x impact (1-5 each, marked as judgment, not data). Include the student's starting view and test it fairly; rank seasonality or other boring explanations honestly. Name the cheapest first test. Mark any group or cutoff chosen after seeing the data.

## Gate 3: Panel review

Role-play the people who would argue with the stack (decision maker, engineering, data, support, design, plus a sceptic) using different models where possible (Opus, Sonnet, Haiku). Give each the same brief and the evidence. Run up to three rounds until positions align or the split is clear. Return: changes applied, remaining splits and who holds them. Label as role-play.

## Gate 4: Decision brief

Interview for audience, purpose and tone if not already in the context file. One A4 page, fixed section list: where we are, our view, what to investigate first, options, recommendation, who and by when, the ask. At most 3 sentences per section. Recommend with caveats; separate established from hypothesis; asks per person with dates. Check that it prints on one page.

## Gate 5: Model and visuals

When the student asks to model an assumption: sliders for the assumptions, a sensitivity bridge or grid, a per-item version, and a plain statement of what the model cannot see. Call it a scenario, not a forecast. Use the `dataviz` skill: one hue per job, light and dark, hover tooltips, view-as-table fallback. Check with a screenshot before sharing.

## Gate 6: Clickable prototype

Self-contained HTML in the working folder, built from the brief. Show today beside proposed, label which is which, and label anything assumed (layout, wording, timings) versus real data. Add a standing "hypothesis, not a forecast" note where it applies. Check light and dark and console errors by screenshot. Then run Gate 3 again on the prototype (panel review) and apply must-fix items.

## Optional closing steps

Offer, don't assume: a 45-second video built from the brief with the same sections and wording; a prompts log; an update to the Working context in `CLAUDE.md` (only on request). Then remind the student that saving needs "save my work".
