# Topics to discuss with the guide at Review IV

The proposals are a starting point. _(Team to confirm before the review.)_

## 1. Neck strain and eye strain (Review III, observation 1)

**Question:** do we add this, and in which form?

| Part | What a phone can measure | Problem |
|---|---|---|
| Neck strain | Tilt of the phone | A rough hint only. The phone knows its own angle, not that of the head: lying down, or a phone on a table, looks the same as a bent neck |
| Eye strain, distance | Distance between eyes and screen | Needs the front camera while the phone is used. At [Review I](../review-1.md) (observation 2) we answered the wish for non-invasive monitoring with "no cameras" |
| Eye strain, time | Long use without a break | KinSync already records screen time on the phone |

**Our proposal:** no camera. If the guide wants this topic covered, a gentle "time for a break" hint after long
use without a pause. It needs no new data. Phone tilt could be tried later as an experiment.

**Decision needed:** leave it out, break hint only, or also a tilt experiment.

## 2. Care helper role (Review III, observation 2)

**Plan for Phase 4** ([FR-8](../../../specs/requirements.md)): a person who looks after the elder ticks off
medicine, water and meals each day. The family sees what is done or missed.

- It gives no nutrition analysis, dosage advice or medical advice.
- Unlike everything so far, this information is stored on the server. It therefore needs the elder's separate
  consent.

**Decision needed:** is this small version enough for Review V?

## 3. Unusually long silence during the day

**Today:** KinSync expects one sign of activity each morning. If something happens after the first unlock, the
family is told only after the next morning's deadline, which can be about a day later
([ADR-0007](../../../design/decisions/0007-phone-computed-check-in-deadline.md), known limit).

**Idea for Phase 4:** also learn the longest usual pause during the day, and ask "Everything OK?" when it is
clearly exceeded.

- Benefit: hours instead of a day.
- Cost: more questions to the elder, more false alerts, and more messages to the server, which then learns a
  little more about when the phone is used.

**Decision needed:** do we give this priority over the care helper role in Phase 4?

## Record the answers

Enter them in [review-4.md](../review-4.md) under "Feedback" and link each to a Phase 4 deliverable.
