# How Rook Dispatch decides who gets pinged

**Status:** Draft for review by the Staff Engineer, Dispatch · **Applies to:** Release 4.2 (shipped 12 August 2026)
**Sources:** `dispatch-routing` code (`config.py`, `routing.py`, `offer.py`, `history.py`, `availability.py`), CHANGELOG, Rook wiki (Glossary, 4.1 and 4.2 release pages)

## Purpose

When a callout comes in, Dispatch builds an ordered list of available responders and offers the callout to them one at a time until someone takes it. This page describes how that order is built and how the offer moves down it. Ranking decides **the order** responders are asked in, not **whether** they are asked: every available responder in the region is on the list.

## Step 1: Who is eligible

Dispatch takes every responder marked available in the callout's region at that moment. The responder or their handler sets availability in the app, and routing never changes it.

## Step 2: Scoring

Each responder gets a **routing priority** score built from three inputs. Each input runs from 0 to 1.

| Input | How it is calculated | Weight (4.2) | Weight (4.1) |
|---|---|---|---|
| **Proximity** | Road-network travel time to the incident. 1.0 at zero minutes, falling linearly to 0.0 at the 45-minute horizon. Anyone further out scores 0. | **0.60** | 0.45 |
| **Recent acceptance** | A running score per responder (see Step 4). | **0.25** | 0.40 |
| **Capability match** | Share of the callout's required capability tags the responder holds. 1.0 if the callout requires none. | **0.15** | 0.15 |

**Routing priority = 0.60 × proximity + 0.25 × recent acceptance + 0.15 × capability match**

Responders are sorted from highest score to lowest.

## Step 3: Offering

The callout is pushed to the top-ranked responder's phone. Each responder has a **60-second ping wait** (90 seconds before 4.2) to answer. Each offer ends in one of three ways:

- **Taken:** the responder accepts. The callout is assigned and the process stops.
- **Turned down:** the responder declines. The callout moves to the next responder.
- **Missed:** no answer within the ping wait. The offer is withdrawn from the phone and the callout moves to the next responder.

If the end of the list is reached without a taken ping, no responder is assigned.

## Step 4: How recent acceptance changes

- Every responder starts at **0.5**.
- A taken ping adds **0.08**.
- A turned-down **or missed** ping subtracts **0.12**. The code records both the same way.
- The score is held between 0.0 and 1.0.
- The score does not move back toward 0.5 over time. A code note from 2019 debates adding that recovery and leaves it undecided.

## Worked example (4.2 weights)

Two responders, both holding every required capability tag:

| | Responder A | Responder B |
|---|---|---|
| Travel time | 9 min, so proximity 0.80 | 22.5 min, so proximity 0.50 |
| Recent acceptance | 0.50 | 1.00 |
| Capability match | 1.00 | 1.00 |
| **Score under 4.2** | 0.48 + 0.125 + 0.15 = **0.755** | 0.30 + 0.25 + 0.15 = **0.700** |
| **Score under 4.1** | 0.36 + 0.20 + 0.15 = **0.710** | 0.225 + 0.40 + 0.15 = **0.775** |

Under 4.2, A is pinged first. Under 4.1, B would have been.

## Constraints and ownership

- **Changes ship with releases.** All weights, points and timeouts live in `config.py` and ship with the monthly release. Handlers cannot adjust them at runtime, and changes must be raised with the Engineering Manager.
- **Supply depends on availability data.** Rook Supply reads the responder availability record to schedule equipment servicing. Its shape is a contract, so changes need the Supply team's sign-off.
- **Owner:** the Staff Engineer, Dispatch. The Engineering Manager covers when she is out.

## Open questions for review

1. Should turned down and missed pings carry the same penalty?
2. Should the recent-acceptance score recover over time? (This is the open 2019 note.)
3. Was applying the 4.2 weights uniformly to all responders, including those who have been turning pings down, a deliberate decision? (Raised by the Engineering Manager on 14 August.)
