# Rook Industries — course working file

## Session scope — Product School lab

This directory is coursework for Product School's "Claude Code for PMs"
certification. Everything in it is a fictional teaching scenario.

- Do not save anything from this session to memory, to a user profile,
  or to any file outside this directory.
- Do not carry context from this directory into unrelated sessions.
- Rook Industries is not a real company. Nothing here is a fact about
  the world.
- Answer only the question the student asks, from the sources they
  name. Don't investigate beyond it or offer a theory about what
  Release 4.2 changed unless they ask for one.
- Read and write only within this directory.
  Exceptions, for the course-setup and wrap-up skills only:
  - When the student asks you to check their setup, save their work or wrap up a session, that request is their yes. You may run the GitHub command-line program installed at ~/.ccpm/gh for those checks and saves, and look in that folder to find it.
  - For a repair, first tell the student in one plain sentence what you are about to do, and act only after they say yes. Repairs may: run that GitHub program (including setting this folder's own git sign-in setting and changing this repo's visibility back to Public); copy the student's own course files into this directory from another folder on their computer (copy only; never move, edit or delete the originals); and rename something outside this directory that blocks setup, by adding "-old" to its name (never delete it).
  Outside this directory you still never write, edit or delete anything else.

<!-- Keep the block above at the top of this file. Everything you add
     during the course goes below this line. -->

---

## Working context

I'm the new PM for **Rook Dispatch**, taking over from Priya Raghunathan,
who left on 21 Aug 2026 with no overlap. Marcus's 28 Aug wiki comment says
I started "Monday", so the week of 24 Aug. Sources: rook-wiki (About Rook,
Glossary, Team directory, Releases, Q3 roadmap, Product briefs, 4.2 page and
comments) and `00-rook/company/notes/handoff-from-priya.docx`.

### Company and products
- Rook sells software directly to independent masked **responders** and
  their **handlers**. It employs no responders. 241 staff, mostly remote,
  HQ at Site Aleph. Subscription priced per active responder.
- **Hard rule:** Rook never stores a responder's legal identity and can't
  reconstruct it. Never propose work that assumes otherwise, and read
  Security Policy 4.1 before designing anything that touches responder records.
- **Rook Dispatch (mine):** an incident arrives → Dispatch ranks available
  responders → pings the top one's phone → taken, turned down or missed →
  moves to the next. Handlers use a desktop web console; responders use a
  phone app.
- **Rook Supply:** requisitions, maintenance, field failure reports, for
  handlers and quartermasters. Supply reads Dispatch's Responder
  Availability Record, so changing its shape needs Supply's sign-off.
- Monthly release train (4.x). Routing config ships with the release;
  handlers can't change it. Code: `00-rook/code/dispatch-routing/`.

### Vocabulary
- **Callout** (request to attend an incident); **ping** (one callout offered
  to one responder); **taken / turned down / missed** (missed = no answer
  before the **ping wait** ran out, recorded separately).
- **Acceptance rate** = share of pings taken (headline metric, reported
  weekly). **Time-to-accept** = median seconds from ping to taken.
  **Coverage gap** = no available responder had the required **capability
  tags**; counted separately from low acceptance.
- **Routing priority** = ranking score from proximity (travel-time
  estimate), availability, capability match and recent acceptance. Turning
  down or missing a ping lowers recent acceptance, which lowers later rank.
- **Cover identity**, **quartermaster**, **mutual aid** (unsupported; Q4
  exploration list).

### People (comments use roles; names from the Team directory)
| Role | Name | Owns / why it matters |
|---|---|---|
| Director of Product | Helen Achebe | My director; roadmap and commitments |
| Engineering manager | Marcus Oyelaran | Dispatch engineering; first stop; can pull rough numbers |
| Staff engineer | Wen Li (Berlin) | Built the ranking logic; away 14–24 Aug; no doc explains it |
| Product designer | Sofia Marino | Console, phone app, September interviews |
| Data analyst | Ravi Menon (Singapore) | The numbers; weekly acceptance report |
| Support lead | Nadia Hoffmann (Berlin) | Tickets; hears handler complaints first |
| Previous PM | Priya Raghunathan | Left 21 Aug |

### Releases (wiki Releases + routing CHANGELOG)
- **4.0** (7 Apr): console navigation, profile redesign, routing override audit log.
- **4.1** (16 Jun): proximity uses travel time not straight-line distance,
  bulk callout, push reliability.
- **4.2** (12 Aug): ranking weights changed (proximity 0.45→0.60, recent
  acceptance 0.40→0.25, capability match 0.15 unchanged), ping wait 90s→60s,
  console filters persist, three defect fixes.

### Roadmap and briefs (roadmap last reviewed 30 Jun, before 4.2; Priya owns all)
- Committed for 4.2: change to who gets pinged and ping timeout tuning
  (both shipped); **Availability Confidence** (in neither the release notes
  nor the changelog; status unknown).
- Committed for 4.3: requisition approval chains (Supply). Brief proposes a
  second approval over $2,000 plus several extras; phasing undecided.
- Exploring for Q4: handler phone app (Sofia; unstaffed; brief dated 8 Sep),
  shared cover between responders.
- Bulk Callout and Routing Override Audit Log have briefs; the release
  notes show them shipping in 4.1 and 4.0.
- Changes to committed items go through Product.

### Where things stand
- Since 4.2, fewer pings are taken and handler complaints are up. Nadia
  (18 and 26 Aug): callout tickets about 3x normal, flat since; roughly two
  thirds "phone never goes off", one third "gone before I could answer". She
  links the second to the 60s wait and can't explain the first.
- On record as opinion: Priya and Marcus expect a seasonal August dip that
  recovers in September; Priya argues against reverting 4.2. No numbers in
  the wiki confirm or refute this. The database now shows the dip is mostly
  missed pings, not refusals (see Learned in Module 2).
- Unanswered: Marcus asked on 14 Aug whether the ranking change was meant to
  apply to responders who've been turning jobs down. Wen Li hasn't answered.
- Marcus and Nadia plan to regroup on 4.2 with me, with Nadia's ticket
  breakdown.
- Open items from Priya: (1) agree with Helen which items cut from 4.2 are
  still Q3 commitments; (2) write down how Dispatch decides who gets pinged
  (done: `01-origin-story/how-dispatch-ranks-responders.md`, pushed to GitHub,
  awaiting Wen Li's review); (3) expect tickets on console filter
  persistence, which Priya calls cosmetic. Tickets say otherwise: 13 since
  12 Aug against 2 before, with silent resets and at least two cases of a
  hidden filter causing missed responders.

### My goal and 2-week plan (from my onboarding interview)
- **Goal:** resolve the 4.2 problem within 90 days. Give Helen a data-backed
  recommendation within 2 weeks. "Resolved" = acceptance rate back to its
  pre-4.2 level.
- **My starting view (to be tested, not a finding):** the August dip is
  mostly seasonal, but I'd still revert the ping wait from 60s to 90s first,
  with Helen's agreement. Tell Marcus before proposing any `config.py` change.
  Tested in Module 2: seasonality is at most partial. The cause looks like
  the ping wait plus the rank penalty. Earlier Augusts from Ravi are still
  needed.
- **Biggest risk:** not enough data to be sure, since several changes landed
  at once.
- **Data:** I can query `rook-database` (callouts, pings, responders,
  handlers, support_tickets, travel_times). It covers 29 Jun to 6 Sep 2026
  only, so earlier Augusts must come from Ravi.
- **Plan:** days 1-2 data; 3-4 Nadia, interviews, Sofia; 5-7 Wen Li on
  ranking and Marcus's 14 Aug question; 8-10 separate the causes and hold the
  4.2 regroup; 11-12 write the recommendation; 13-14 take it to Helen and
  settle the Q3 commitments. Full checklist:
  `01-origin-story/onboarding-checklist.md`.

### Learned in Module 1
- How ranking works (from the routing code): everyone available is on the
  list; the score is 0.60 proximity + 0.25 recent acceptance + 0.15
  capability match. A missed ping costs the same 0.12 as a turned-down one,
  and the recent-acceptance score never recovers on its own (open 2019 note).
- Open questions in my ranking write-up for Wen Li: same penalty for missed
  and turned down? Should the score recover over time? Was applying the 4.2
  weights to responders who'd been turning pings down deliberate?
- Not yet read: wiki Research, Company and Rook Supply pages; the
  `06-sidekicks/briefs/`. (`05-super-speed/director-request.txt` is now read:
  see Learned in Module 5.)

### Learned in Module 2
Label: **established** (from data), **hypothesis**, **not tested**.

- **Method:** pre-4.2 = 29 Jun to 11 Aug (about 6.3 weeks), post-4.2 = 12 Aug
  to 6 Sep (about 3.7 weeks); compare per week. The week of 10 Aug straddles
  the release. The database has no response-time column and no ranking
  scores. Ticket categories were grouped by keyword, so counts are
  approximate.
- **Interviews:** four handlers (Ambrose, Dot, Kip, Halloran), 2-5 Sep,
  run by Sofia. Anecdotal, no counts or timings. Three describe callouts
  "gone before I could answer", all four place the change in August, and
  Dot and Kip describe responders left quiet while others are overloaded.
  Halloran's points are mostly Supply, not Dispatch.
- **Established (database):** missed pings went from about 4 to 21-38 a week
  after 12 Aug; turned-down pings stayed flat. Acceptance fell from about
  77% to 54% in the week of 10 Aug and had recovered to 73% by 31 Aug. Four
  of 16 responders (Vesper, The Undertow, Meteor Mite, Farlight) fell from
  about 49 to 3 pings a week combined; the other 12 absorbed the load. They
  share no area, and no tag except hazmat-tolerant (all four carry it, but
  so do 4 of the other 12, who kept their pings: a lead, not a cause).
  Callouts also dipped about 20% in the
  week of 10 Aug and were still about 9% below baseline on 31 Aug.
- **Established (tickets):** 15 "gone before they could answer" tickets
  from 11 responders, none before 12 Aug; 30 "quiet responder" tickets
  about Farlight, The Undertow, Halfmoon and Corporal Ashgrove, matching
  Nadia's two-thirds to one-third split. Weekly tickets 5-9 before, 21-32
  after. Farlight's first ping after 5 days, and The Undertow's after 9
  days, were both missed. Vesper and Meteor Mite show the drop in the data
  but have no tickets, so tickets undercount.
- **The wait change may not have reached handlers in a usable way:** several
  tickets ask "is there a set time to answer?" and whether the responder's
  account is still active. Correction: the 4.2 release page says the notes
  were published to handlers on release morning and name the cut from 90 to
  60 seconds, so it was mentioned. The gap may be reach and plain wording,
  and the responders on the phone app (hypothesis).
- **The four quiet responders weren't unusual refusers before 4.2:**
  turn-down rates 15-29% against about 21% overall. This bears on Marcus's
  14 Aug question.
- **Hypothesis (not a finding):** the 60s wait turns slow-but-willing
  replies into missed pings; a missed ping lowers rank and the score never
  recovers on its own, so early missers get fewer pings, can't rebuild, and
  go quiet while the rest absorb the work. Severity looks like a spectrum:
  Farlight and The Undertow collapsed, Halfmoon and Corporal Ashgrove
  declined mildly.
- **Not tested:** the 60s mechanism (no response times); the no-recovery
  rule (Wen Li hasn't confirmed it); whether the 0.12 penalty applies to the
  raw acceptance score or the final score, given the weight fell from 0.40
  to 0.25; seasonality (needs earlier Augusts from Ravi); why these
  responders and not others with similar misses.
- **Added questions for Wen Li:** does the 0.12 apply to the raw score or
  the final score (answered by the code: raw; see below)? Was the shorter
  wait communicated to handlers anywhere?
- **Would prove it wrong:** the four's misses come after their ping decline;
  Wen Li says the penalty recovers or is capped; Ravi's earlier Augusts show
  the same dip and spread; response times show no pile-up between 60s and 90s.
- **Working rule:** label every statement as established, hypothesis or not
  tested, and give its source.
- **Tickets, timing (established):** 155 tickets 29 Jun to 7 Sep. "Gone
  before they could answer" tickets start on release day (12 Aug, #3049).
  "Quiet responder" tickets start 5 days later (17 Aug, #3068) and peak the
  week of 24 Aug, which is the order the lock-in hypothesis predicts. Every
  gone-before-answer and quiet ticket I read is still open.
- **Interviews vs tickets (established):** the two sources agree on the same
  themes: gone before answer (3 handlers; 15 tickets), quiet vs busy
  responders (2 handlers; 30 tickets), handlers can't see why (3; about 12),
  filters resetting (1; 13), alerts / dark mode / text size (3; about 5), and
  Supply (1; about 13). Ticket counts are keyword-grouped and approximate.
- **The two sources cover different responders:** only one of the four
  interviewed handlers filed a ticket (Mr. Ambrose, #3051), yet Vesper and
  Meteor Mite show the same drop in the data (about 14 to 5 and 11 to 4 pings
  a week). Tickets cover Farlight, The Undertow, Halfmoon and Corporal
  Ashgrove, who weren't interviewed.
- **Deliverable:** `ticket-timeline-4-2.html` in this folder: weekly stacked
  columns, a day-by-day timeline with an Interviews lane, a theme matrix
  linking interviews to tickets, and a table linking each signal to 4.2 and
  the hypothesis. Built with the dataviz skill, validated in light and dark.
- **Pings check (established, database):** weekly acceptance 76.7, 77.1,
  76.4, 75.0, 77.6, 77.9 before, then 54.2 (10 Aug), 65.8, 66.7, 72.7 (31 Aug).
  Missed pings 2-6 a week before, then 38, 28, 24, 21; turned-down flat.
  The quiet four (Vesper, The Undertow, Meteor Mite, Farlight) each had 4+
  misses in 12-18 Aug and none of the other 12 collapsed: combined pings
  about 49 to 3 a week. Dose-response by first-week misses (4+: 12.2 to 1.9;
  3: 14.1 to 18.9; 2: 9.6 to 11.8; 1: 9.6 to 11.3). The 4-miss cutoff was
  read off the data afterwards, so it is a lead, not a rule. This is the
  order-of-events check: misses came first.
- **Deliverables in this folder:** `pings-summary-4-2.html`,
  `pings-by-responder-4-2.html` (16 small multiples, quiet four first),
  `one-pager-4-2-strategy.html` (5 sections, 3 sentences each),
  `one-pager-4-2-recommendation.html` (for Helen, Marcus, Nadia, Wen Li,
  Ravi) and `strategy-hype-video-45s.mp4`. Also:
  `responder-journey-farlight-4-2.html` (one responder's pings and tickets in
  order, five steps linked to 4.2), `responders-compared-4-2.html` (heatmap,
  scatter, dumbbell and table for all 16, click for detail) and
  `responder-lenses-4-2.html` (six lenses: volume, misses, refusals,
  tickets, capability tags, handler and area).
- **Hypothesis stack (final, after the stakeholder debate):**
  `hypothesis-stack-4-2.html` ranks 11 hypotheses in three groups by
  likelihood given the evidence, each with for/against bullets, a label
  (established / hypothesis / not tested) and a confidence x impact score
  (1-5 each, my judgment, not data). Causes: 1 the 60s wait may turn slow
  replies into missed pings (20), 2 lock-in, step 2 of the same chain (12),
  3 seasonality (6; ranked third, first to test), 4 proximity weight (4).
  Side issues: 1 filters (6), 2 in-memory scores (3), 3 stale or home
  location (3), 4 hazmat tag (4; by score it would sit above 2 and 3).
  Process gaps: 1 no requirement for how the changes interact (15), 2 the
  wait change didn't reach handlers usably (6), 3 Availability Confidence
  not visible (2; cheapest first question to resolve).
  **Correction:** an earlier draft of this note had proximity 3rd and
  seasonality 4th, and hazmat 2nd among side issues. The debate moved them
  (the Meteor Mite / The Gale pair, same handler and area, moved opposite
  ways, weakening proximity). Wen Li's persona withdrew a "deliberate 2019
  choice" claim: the code only says "same either way".
- **Stakeholder debate (role-play, not the real people):** six persona
  agents (Helen, Marcus, Wen Li, Nadia, Ravi, Sofia; Opus and Sonnet)
  debated three rounds and all accepted the order. Changes applied: label
  seasonality "not tested, first to test"; say the score doesn't recover on
  its own (an accepted ping adds 0.08) and that four misses cost 0.12, about
  9 minutes of travel time; note the quiet-four group and 4-miss cutoff were
  chosen after seeing the data. Split left: Sofia wanted handler
  communication first among process gaps; Nadia wanted handlers told the
  wait now. Published as a private artifact (slug
  `183dfe07-d848-437a-9bb7-b6ba15799574`); I share it from claude.ai.
- **Restore-90s model (hypothesis, scenario not forecast):** no response
  times, so sliders set how many extra missed pings come back (95 extra over
  the four weeks since 10 Aug) and how many are taken (78%, the pre-4.2
  split). Pre 76.8%, observed 64.7%. All back = 75.8%; 75% back = 73.0%;
  50% = 70.2%; 25% = 67.5%. Reaching the pre-4.2 rate needs about 90%+ back
  and about 90%+ taken. Pages: `model-restore-90s-4-2.html` (line),
  `model-restore-90s-bridge-grid-4-2.html`, `model-restore-90s-full-4-2.html`
  (all views, shared sliders), `responders-restore-90s-4-2.html` (per
  responder; extra misses sum to the same 95).
- **Normal-range baseline (established, rough: six weeks, no earlier
  Augusts):** pre-4.2 acceptance 76.8% (74.7-78.9%); missed 4 a week (1-7);
  every week since is outside it, acceptance on 31 Aug still about 4 sd
  low. `responders-normal-range-4-2.html`: the quiet four are -12 to -17 sd
  on pings; Corporal Ashgrove and Halfmoon are about -4 sd (a spectrum);
  10 of 16 are above their own normal. **Refinement:** the quiet four did
  not drop at once: 43, 16, 6, then 3 pings a week, still sliding on 31 Aug
  while acceptance recovered because the other twelve took more. The 15.1 a
  week average hides this. Restoring 90s alone would not return that volume
  (hypothesis).
- **Responder comparison (established, database):** quiet four = Vesper,
  Farlight, The Undertow, Meteor Mite. Pings a week combined 48.7 to 15.1;
  the other 12 went 123.9 to 149.4. Quiet four's pings missed since 12 Aug:
  33 of 56, against 77 of 555 for the other 12. Farlight: 75 pings before
  (55 taken, 3 missed), 11 after (7 missed, 2 taken), 11 tickets from Linda
  Pruitt from 17 Aug, all open. Kip handles Meteor Mite (quiet) and The Gale
  (up), so the handler doesn't line up with who went quiet.
- **Capability tags (lead, not a cause):** all four of the quiet four carry
  hazmat-tolerant, and no other tag is on all four. But 8 of 16 responders
  carry it and 4 of those kept their pings. Not tested: whether hazmat
  callouts get slower answers (the callouts table has no required-tags
  column). New question for Wen Li.
- **Gap, location (not tested):** the data has no response times, ranking
  scores or location at the moment of a ping, so whether proximity matching
  picks the closest responder is untested. Proximity weight rose 0.45 to
  0.60. Ask Wen Li whether proximity uses live location or home area. Added
  to both one-pagers and the ticket timeline.
- **Recommendation (hypothesis-based, with caveats):** restore the ping wait
  to 90s (tell Marcus first, Helen agrees); if Wen Li confirms, soften the
  missed-ping penalty and let it recover; tell handlers what the wait is.
  Success = missed about 4 a week, quiet four about 12 pings a week each,
  acceptance about 77%. Timing: answers by day 7, regroup days 8-10, to
  Helen by day 14.
- **Read in the code (established, `history.py`, `config.py`, `offer.py`):**
  - A missed ping and a turned-down one cost the same 0.12 (`record_declined`
    says "same either way"); an accepted ping adds 0.08.
  - The 0.12 applies to the raw 0-1 acceptance score (everyone starts at
    0.5), then is weighted. A miss moves the final score by 0.12 x 0.25 =
    0.03 under 4.2, down from 0.12 x 0.40 = 0.048 under 4.1. The weight
    change made each miss cost less, not more. The whole acceptance part
    is worth 0.25 of the final score, and falling from 0.5 to 0 costs
    0.125, about 9 minutes of travel time (45-minute proximity horizon).
  - No recovery: the score changes only when a ping is answered (2019 TODO
    about easing back is still open), so someone who is not pinged cannot
    earn credit back.
  - `offer.py`: at the 60s deadline the offer is withdrawn from the phone
    and counted MISSED; every responder ahead of the one who takes it is
    penalised, and nobody is told the wait changed. This confirms what
    "gone before I could answer" means.
  - Offers go one at a time, each with its full 60s window, and the scores
    live in an in-memory dict in `history.py` (not tested: whether they are
    persisted elsewhere; the long collapse in the data suggests they are).
  - `travel_time_minutes`, `push_to_device` and `poll_device` are stubs, so
    live location vs home area stays unknown.
- **What the code does to the hypothesis:** the trigger looks like the 60s
  wait creating many more misses (about 4 to 21-38 a week); the no-recovery
  rule makes them stick. The rank penalty per miss is small, so the claim
  that it alone explains the collapse to about 1.5 pings a week is not
  supported yet. Not tested: whether responders in a region score close
  together; needs real ranking scores.
- **4.2 written requirements vs the code (established, wiki 4.2 page, Q3
  roadmap, CHANGELOG, `config.py`):** every 4.2 requirement is a one-line
  roadmap item or release note; no brief, acceptance criteria or success
  measure exists for any of them.
  - **Aligned:** "weight proximity more heavily" (0.45 to 0.60); "proximity
    weighted more heavily relative to recent acceptance" (acceptance 0.40
    to 0.25; the roadmap line only says raise proximity, so cutting
    acceptance goes slightly beyond it, though the release page and
    changelog record it); "ping timeout tuning" (90s to 60s, no target
    value or reasoning written down).
  - **Not found in this code:** Availability Confidence (Committed for 4.2,
    "show a confidence score alongside stated availability"). It is not in
    `availability.py`, the changelog or the release notes. It may live in the
    console, so "not in the routing code", not "not built". Ask Helen or
    Marcus where it stands.
  - **Can't check here:** console filter persistence (changelog says "not in
    this service") and the three defect fixes (duplicate push, capability
    tag order, coverage report time zone), which the changelog doesn't list.
  - **Not covered by any requirement:** whether a timeout should cost the
    same as a refusal (code: yes); whether the new weights apply to
    responders who have been turning jobs down (Marcus's 14 Aug question;
    the config doesn't distinguish); any expected effect on acceptance; and
    the two changes interacting (a shorter wait means more misses, each
    counted against the responder). The gap is in the requirements, not a
    code deviation. It fits the quiet-four pattern but is not proven.
- **Still open:** Availability Confidence status (Helen or Marcus); Wen Li's answers (was the same penalty for missed and
  turned down intended, should the score recover, why pings fell so far if
  a miss costs 0.03, live location vs home area for proximity, whether
  hazmat callouts behave differently, whether the yes-streak scores are
  saved anywhere or reset on every service restart: `history.py` keeps them
  in a plain in-memory dictionary `_scores = {}` and the code shown has no
  storage, and the monthly release is a restart); Ravi's earlier Augusts and response
  times; Marcus's 14 Aug question. Answered by the code, no longer open:
  same penalty (yes), recovery (none), raw vs final (raw).

### Learned in Module 5
- **Helen's request (`05-super-speed/director-request.txt`):** engineering
  says the fix is small enough to ship this afternoon, but she doesn't want
  "a number quietly changed". Wen Li left a note beside the code years ago
  asking whether it should work this way, and nobody answered (the 2019
  note on easing the score back). Before anyone touches code she wants a
  one-pager, rough is fine, clickable even better, showing what we would
  build instead "from the point of view of the person it happens to".
- **My brief (rebuilt, for engineering to scope the work):**
  `05-super-speed/brief.md` and `one-pager-4-2-brief.html` (one A4 page, 7
  sections): where we are, our view (a stuck score, not a number), what to
  investigate first (response times, Wen Li's answers, earlier Augusts),
  four options for a way back (A restore 90s, B cheaper miss, C recovery
  over time, D one-off lift), our recommendation (A first with success set
  in advance, then B and C together with scores saved if Wen Li confirms; D
  as fallback), who and by when, and the ask: agree the hypothesis order.
  `brief-hype-video-45s.mp4` is rebuilt from this brief (45s: title plus
  the 7 sections, same headings and wording, with a label on each).
  The brief's evidence line now links the prototype.
- **Prototypes (all in `05-super-speed/`, self-contained HTML, light and
  dark, built from the brief; layouts, wording and reply times are assumed,
  data is real, nothing proposed is built):**
  - `prototype.html`: Vesper's two phones side by side, a 60 s wait against
    a 90 s wait, reply-time slider, six steps (the last, "The way back
    (proposed)", shows options A-C), score panel labelled for the team only,
    and a standing "hypothesis, not a forecast" banner with the still-quiet
    case (Farlight 12 to 0, The Undertow 12 to 1).
  - `responder-phone-prototype.html`: one phone (home, ping with countdown,
    taken, missed, passed on, This week, What changed 4.0/4.1/4.2, profile).
    Switch between Today's app and the proposed version; pick Vesper,
    Farlight, The Gale or Meteor Mite; text size; shows real weekly pings
    and missed counts.
  - `handler-console-prototype.html`: handler console (My responders board,
    responder detail, Enter incident). Today never shows a score or a
    reason; Proposed adds Quiet / Busier than usual flags, a quiet-and-busy
    pairing, and missed counts for the handler's own responders only, with
    Hide and "not for performance reviews". Incident uses the signed-in
    handler's own responders and tags; the 60/90 choice is a demo-only
    control.
  - `final-prototype.html`: existing rules and changed rules side by side,
    each with console and phone, a rules table, a data table, one "send the
    same callout in both worlds" button and a shared reply-time slider
    (same reply: 60 s misses at 75 s, 90 s catches it). `side-by-side.html`:
    the simpler one-console-one-phone version for illustration. Both embed
    the two prototypes inside the file, so if those two are edited the
    embedded copies must be regenerated.
- **Panel review of the prototypes (role-play, not real people):** ten
  personas (Vesper, Farlight, The Undertow, The Gale, Nightwell; Aunt Dot,
  Kip, Linda Pruitt, Desmond Okafor, Marjorie Sung; three Opus, four
  Sonnet, three Haiku) reviewed all three prototypes over three rounds.
  Must-fix, all applied: the false "no change to your standing" line
  (a miss lowers rank, same as a refusal); the incident simulator pinging
  Vesper whoever signed in; label today against proposed; "hypothesis, not
  a forecast" plus a still-quiet case; a proposed way-back screen; missed
  counts shown to the handler's own responders only, with Hide; no fake
  precision on responder screens ("about 6 min away" removed); busy and
  quiet states. Not built: a "tell me too" alert for handlers (Aunt Dot's
  ask, also needed on the board) and a report-a-quiet-responder path.
  Small known gaps: score maths still in the story page's team-only side
  panel; text size only scales what the page controls.
- **Recommendation and further recommendations** (on the hypothesis stack
  page): restore 90s alone after telling Marcus and getting Wen Li's answers;
  success = missed about 4 a week, quiet four about 12 pings a week each,
  acceptance about 77%; stop and rethink if misses fall but the quiet four
  stay quiet, or earlier Augusts show the same dip. Eleven further actions
  A-K (tell handlers the wait now, fix the silent filter resets, weekly
  early-warning numbers, one question set to Wen Li, one change at a time,
  cheaper miss, recovery over time, one-off lift as a fallback, a brief for
  every routing change, Availability Confidence and the Q3 roadmap, revisit
  proximity only after the 90s result).
- **Prompts saved:** my typed prompts are filed in every class's
  `prompts.md` (`01-origin-story` to `06-sidekicks`, split by theme; save
  and merge commands are left out). `05-super-speed` now runs to prompt 18
  (including the must-fix, side-by-side and blank-data prompts) and
  `06-sidekicks` to prompt 19. The "What I found" lines in
  `06-sidekicks/prompts.md` are still blank.
- **Module 6 (built):** `.claude/skills/review-checklist/` (12 checks for a
  brief; flagged five points on my own brief, top three fixed in
  `05-super-speed/brief.md`, `one-pager-4-2-brief.html` and the video),
  `.claude/skills/idea-to-artifact/` (interview, data, hypotheses, panel,
  brief, model, prototype) and a Monday 08:42 London scheduled task that
  reviews the four briefs (report stays in the session; no `monday-run.md`
  written yet). Final presentation: `06-sidekicks/final-presentation.html`
  (13-panel Marvel-style animated deck, "The Snap") and
  `final-presentation-hype-60s.mp4` (60s, voice-over and original music).

### Output preferences (how I like findings shown)
Taken from what I asked for in Module 2; follow these unless I say otherwise.
- **Show timelines as a visual, not only a table.** I asked for "a better
  visualization of the timeline" after getting a table. Lead with the chart
  and keep a summary table alongside it.
- **Put sources side by side in one view.** I asked for tickets and interviews
  "in the same visual", so combine sources on one timeline or matrix instead
  of separate charts.
- **Always link each finding to Release 4.2 and the hypothesis step**
  (trigger, lock-in, separate issue) in a summary table.
- **Summaries are short:** a takeaways list, or one combined hypothesis, with
  what is established, what is a hypothesis and what is not tested.
- **Format and location:** a self-contained HTML file in this course folder,
  shown in the preview panel (render it, don't just name the path). Use the
  dataviz skill: one-hue-per-job color, light and dark mode, hover tooltips,
  a "view as table" fallback, and a screenshot check before sharing.
- **Per-item views:** when a finding is about several responders, show one
  small panel each with a shared scale, the affected ones first and
  highlighted. For comparing all of them, use a heatmap sorted by change,
  a scatter, a before/after dumbbell and a click-for-detail panel; for a
  deeper look, one responder's journey (every ping and ticket in order,
  then numbered steps with a big number each).
- **Lenses:** when I give a list of lenses, build them as tabs on one page
  that re-sort and re-colour the same cards, with a short summary line per
  item and a table fallback. Confirm an undefined list ("six lenses") with
  me before building.
- **Corrections:** if a new result contradicts something I was told or saved
  earlier, say so plainly and fix it in this file.
- **Readability:** prefer cards with one big number over dense paragraphs
  when I ask for something "more readable".
- **One-pagers:** fixed section list, at most 3 sentences per section, prints
  on one A4 page (check the PDF page count). Before writing a document for
  readers, interview me on audience, purpose and tone first.
- **Recommend with caveats:** state the recommendation, label what is
  established vs hypothesis, and list asks per person (who, what, by when).
- **Video:** when asked, build it from the named source document, same
  sections and wording, 45s unless told otherwise.
- **Scenario models:** when I ask to "model" something, build sliders for the
  assumptions, a bridge or grid for the sensitivity, a per-item version, and
  state what the model can't see. Interview me in rounds before a brief; I
  may re-run an interview with different answers, so replace the old brief
  only when I say so.
- **Save and merge:** I say "save my work" (course save script) and then
  "merge it into main" (fast-forward). Don't commit on my own.
- **Keep it in this folder.** Don't publish outside this directory (see
  Session scope). The one exception so far: a private artifact of the
  hypothesis stack, at my request, which I share myself.
