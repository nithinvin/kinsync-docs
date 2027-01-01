# Review IV — Phase 3: baseline, alerts to the family and vacation mode

> **Draft, prepared 2026-12-29, updated 2027-01-01.** The review is still ahead; complete the fields marked _(fill in)_ afterwards.

- **Date held:** within the 25–29 Jan 2027 window _(fill in)_
- **Evaluator:** Guide
- **Marks:** _(fill in if disclosed)_ / 15
- **Phase demoed:** [phase-3](../../plan/phase-3.md)
- **Commits demoed:** kinsync-api _(fill in)_ · kinsync-android _(fill in)_ (tag `review-4` in both)
- **Material:** [feature map](review-4-material/KinSync_Feature_Map.pdf) ([HTML source](review-4-material/feature-map.html)), [demo script](review-4-material/demo-script.md), [topics for the guide](review-4-material/guide-topics.md)

## What we plan to present
- Answers to the three Review III observations.
- The usual day, learned on the elder's phone from its own data.
- The complete chain on two phones: question to the elder, no answer, phone switched off, alert to the family,
  resolved.
- Last active time: the family sees when the phone was last used and can ask with "Check now"; the elder sees who
  asked and can switch it off.
- Vacation mode.
- New start page "My family" with clearer texts.
- Privacy: what leaves the phone, and which tables the server has.

## Evidence for each rubric parameter

| Parameter (marks) | Evidence |
|---|---|
| Progress towards 50% (3) | [Feature map](review-4-material/KinSync_Feature_Map.pdf), [phase-3 §2](../../plan/phase-3.md) |
| Core functionality (3) | Live demo: usual day, question, alert, last active time, vacation mode |
| Module integration and interface coherence (3) | Two phones and the server together; [API contract](../../design/api-contract.md) written before the code, same 15 endpoints as the live API |
| Technical quality and refinement (2) | 300 unit and 153 instrumented tests (app), 188 tests (backend); [ADR-0007](../../design/decisions/0007-phone-computed-check-in-deadline.md) and [ADR-0008](../../design/decisions/0008-share-last-active-time.md); nightly backups; battery measured over 24 h, about 0.1 % ([phase-3 §7h](../../plan/phase-3.md)) _(replace with the second measurement, which includes the last active time)_ |
| Documentation, teamwork, next-stage readiness (2) | [Traceability](../../specs/traceability.md), [roadmap](../../plan/roadmap.md), [topics for the guide](review-4-material/guide-topics.md) |
| Individual contribution (2) | Table below |

## Feedback / observations received
| # | Observation | From | Our response / action | Tracked in | Status |
|---|---|---|---|---|---|
| 1 | _(fill in)_ | | | | |

## Individual contributions this review
| Member | Work done |
|---|---|
| Sri Hasini Chowdhary G | _(team to fill in)_ |
| Nithin Vinayagamoorthy | _(team to fill in)_ |

## Lessons / notes for next review
- _(fill in after the review)_
