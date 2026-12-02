# Dispatch PM onboarding: 2-week sprint to a 4.2 recommendation

**Goal:** bring Helen a data-backed recommendation on 4.2 within 2 weeks.
**Resolved means:** acceptance rate back to its pre-4.2 level.
**Starting position (mine, to be tested):** August dip is mostly seasonal, but I'd still revert the ping wait from 60s to 90s first.
**Biggest risk:** not enough data to be sure, since several changes landed at once.

## Days 1-2: See the data myself
- [x] List the tables in `rook-database` (callouts, pings, responders, handlers, support_tickets, travel_times)
- [ ] Describe `pings` and `callouts`, then pull weekly acceptance, turned-down and missed counts, 29 Jun to 6 Sep (about 6 weeks before 12 Aug, 4 weeks after)
- [ ] Ask Ravi for earlier years' August numbers: the database starts 29 Jun 2026, so it can't test "August is always soft"
- [ ] Pin down the pre-4.2 acceptance rate: this is the target
- [ ] Ask Ravi to confirm my numbers match his weekly report

## Days 3-4: Listen to the people closest to it
- [ ] Meet Nadia: get her ticket breakdown ("phone never goes off" vs "gone before I could answer")
- [ ] Set up a standing 15 minutes with Nadia
- [ ] Read the Customer interviews and Research page; talk to Sofia about what she heard
- [ ] Read Security Policy 4.1

## Days 5-7: Understand the ranking
- [ ] Walk Wen Li through `how-dispatch-ranks-responders.md`
- [ ] Get Wen Li's answer to Marcus's 14 Aug question: should the ranking change apply to responders who've been turning jobs down?
- [ ] Review the write-up's open questions with Wen Li (turned down vs missed penalty; score recovery over time)
- [ ] Check what the data says about missed pings before and after 12 Aug

## Days 8-10: Separate the causes
- [ ] List what changed together: weights (proximity 0.45 to 0.60, recent acceptance 0.40 to 0.25), ping wait 90s to 60s, August timing
- [ ] Check which numbers each change could and couldn't explain
- [ ] Hold the 4.2 regroup with Marcus and Nadia, bringing numbers and the ticket split
- [ ] Tell Marcus before proposing any `config.py` change (the file asks for this)

## Days 11-12: Decide
- [ ] Write the recommendation: what to change, what the data supports, what it doesn't prove
- [ ] State how I'll measure the effect afterwards, given only some changes are reverted
- [ ] Define the target: acceptance rate back to the pre-4.2 level, by when

## Days 13-14: Take it to Helen
- [ ] Present the recommendation and get her agreement on any ping wait change
- [ ] Settle which Q3 commitments from Priya's list are still live (Availability Confidence, 4.3 requisition approval chains)
- [ ] Agree next steps and owners with Helen

## Watch-outs
- [ ] Don't confuse "no clear data" with "seasonal". If the numbers can't tell, say so
- [ ] Console filter tickets are expected noise; don't let them eat the month
- [ ] Never design anything that needs a responder's legal identity
