# Release 4.2: our view, and what we should build

For engineering, to scope the work · From the Dispatch PM · Draft · A brief, not a fix: it sets the order we check things in and lays out options before anyone changes code.

## 1. Where we are
Since 4.2 shipped on 12 Aug, acceptance fell from 76.8% to 64.7% over four weeks and was still 72.7% in the week of 31 Aug, outside its normal range. Missed pings rose from about 4 to 21–38 a week while turned-down pings stayed flat, and four of 16 responders fell from about 49 to 3 combined pings a week. *Established, from the pings table, tickets and interviews.*

## 2. Our point of view
The 60s wait looks like the trigger, but a stuck score may be what keeps responders quiet. A missed ping costs the same 0.12 as a refusal (`history.py`), the offer is withdrawn and counted missed at the deadline (`offer.py`), and the score changes only when a ping is answered, so a responder who misses early gets fewer pings and has little chance to earn their way back. *Hypothesis: it fits the data and the code, but one miss moves the final score by only 0.03 and we have no ranking scores to confirm it.*

## 3. What to investigate first
In order of likelihood: (1) the 60s wait may turn slow replies into missed pings, (2) lock-in is step two of the same chain, (3) a seasonal August dip, (4) proximity concentrating pings; the top process gap is that no requirement covered how the 4.2 changes interact. Check in this order: ping response times (does a pile-up sit between 60 and 90 seconds), Wen Li's answers (same penalty intended, should the score recover, are scores saved, live or home location), then earlier Augusts from Ravi. *Not tested: we have no response times, ranking scores or earlier Augusts.*

## 4. Options for a way back
| Option | What changes | What it helps | Trade-off |
|---|---|---|---|
| A. Restore 90s only | `OFFER_TIMEOUT_SECONDS` in `config.py` | Stops the extra misses if they are slow replies | Doesn't return the pings the quiet four lost |
| B. Cheaper miss | A missed ping costs less than a refusal in `history.py` | A slow reply isn't punished like a "no" | Doesn't undo scores already lowered |
| C. Recovery over time | Scores ease back toward neutral (the open 2019 note) | A rarely pinged responder can rebuild | Needs scores saved (one number per responder, no legal identity) and a time-based step; check against Security Policy 4.1 before design (not yet read) |
| D. One-off lift | Reset the quiet four's scores by hand | Fast, shows if volume returns | Hides the cause and can recur |

## 5. Our recommendation
Restore the 90s wait first, on its own with success set in advance and judged after two full weeks at 90s (missed pings back to about 4 a week, the quiet four back to about 12 pings a week each, acceptance back to about 77%), then, if Wen Li confirms, build B and C together as one design with scores saved. Treat D as a fallback if the quiet four stay quiet after A. *Hypothesis-based, with caveats: several changes landed at once, A alone could bring acceptance to about 76% only if every extra miss is a slow reply, and we stop and rethink if misses fall and the quiet four stay quiet.*

## 6. Who we need, and by when
Marcus's Dispatch engineering team owns the build; days count from the week of 24 Aug.

| Who | What | By |
|---|---|---|
| Marcus | Be told before any change; scope B and C and say whether scores survive a restart; pull response times | Before any change; day 7 (30 Aug) |
| Wen Li | Answer the 14 Aug question and the score questions | Day 7 (30 Aug) |
| Ravi | Earlier Augusts and response times | Day 7 (30 Aug) |
| Helen | Agree the restore and the success measure | Day 14 (6 Sep) |

## 7. What we need from this session
Agree the order of the hypotheses, which sets what engineering checks first and what it holds off building until the evidence is in. Tell us which rank you would change and what evidence would move it. *Everything above is labelled so the room can see what is established and what is a hypothesis.*

---
Evidence in this folder: `hypothesis-stack-4-2.html` (ranked, scored, with the stakeholder debate), `code-tour-dispatch-routing.html` and `dispatch-process-flow.html` (how a ping becomes a miss becomes a lower score), `model-restore-90s-full-4-2.html` and `responders-restore-90s-4-2.html` (what a 90s revert could and could not recover), `01-origin-story/how-dispatch-ranks-responders.md`, and the click-through prototype `05-super-speed/prototype.html` (Vesper's phone at a 60s and a 90s wait).
