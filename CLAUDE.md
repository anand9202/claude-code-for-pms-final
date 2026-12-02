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
  the wiki confirm or refute this.
- Unanswered: Marcus asked on 14 Aug whether the ranking change was meant to
  apply to responders who've been turning jobs down. Wen Li hasn't answered.
- Marcus and Nadia plan to regroup on 4.2 with me, with Nadia's ticket
  breakdown.
- Open items from Priya: (1) agree with Helen which items cut from 4.2 are
  still Q3 commitments; (2) write down how Dispatch decides who gets pinged
  (done: `01-origin-story/how-dispatch-ranks-responders.md`, pushed to GitHub,
  awaiting Wen Li's review); (3) expect tickets on console filter
  persistence, which Priya calls cosmetic.

### My goal and 2-week plan (from my onboarding interview)
- **Goal:** resolve the 4.2 problem within 90 days. Give Helen a data-backed
  recommendation within 2 weeks. "Resolved" = acceptance rate back to its
  pre-4.2 level.
- **My starting view (to be tested, not a finding):** the August dip is
  mostly seasonal, but I'd still revert the ping wait from 60s to 90s first,
  with Helen's agreement. Tell Marcus before proposing any `config.py` change.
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
- Not yet read: wiki Customer interviews, Research, Company and Rook Supply
  pages; `05-super-speed/director-request.txt`; the `06-sidekicks/briefs/`.
- Next: query `rook-database` for weekly acceptance, turned-down and missed
  counts around 12 Aug (days 1-2 of the checklist).
