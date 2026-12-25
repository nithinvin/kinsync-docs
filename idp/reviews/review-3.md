# Review III — Phase 2: on-device data collection and visualisation

- **Date held:** within the 12–16 Oct 2026 window _(exact date: fill in after the review)_
- **Evaluator:** Guide
- **Marks:** _(fill in if disclosed)_ / 10
- **Phase demoed:** [phase-2](../../plan/phase-2.md)
- **Commits demoed:** kinsync-android `84af3ea` (tag `review-3`) · kinsync-api not changed for this phase (the server runs `e5f0ca1`; `main` at `fa10064` adds only docs and deploy files)
- **Material:** [feature map](review-3-material/KinSync_Feature_Map.pdf) ([HTML source](review-3-material/feature-map.html)), [demo script](review-3-material/demo-script.md), [slide deck](review-3-material/KinSync_Review_III.pptx) ([source](review-3-material/deck/)), [content for each rubric parameter](review-3-material/review-3-content.txt), debug APK

## What we presented
- Answer to Review II observation 1: the feature map, every feature → phase → status.
- Demo phone collecting since 2026-09-14: "Your day so far" summary, "My day" timeline over
  more than one day, live unlock and movement, the debug list.
- Privacy: all of it stays on the phone; the backend still has only `/health` and `/health/db`.
- Tests: 115 JVM and 59 instrumented tests passing; database upgrades v1 → v4 kept all data.

## Feedback / observations received
| # | Observation | From | Our response / action | Tracked in | Status |
|---|---|---|---|---|---|
| 1 | Implement neck-strain and eye-strain detection, measured from the viewing angle and distance of the phone | Guide | Scope decision pending. Proposal (*team to confirm*): neck strain as an optional estimate from the phone's tilt; eye distance not planned, because it needs the front camera and we answered [Review I](review-1.md) observation 2 with "no cameras" | Not yet planned | ⏳ |
| 2 | Add a caretaker role to the app: a person who looks after the elder's medicine, water, food and nutrition | Guide | Scope decision pending. Proposal (*team to confirm*): a small daily care checklist (medicine, water, meals) in the caregiver app; no nutrition analysis or medical advice | Not yet planned; related: FR-1.1, FR-6 | ⏳ |
| 3 | Add a vacation mode, because the elder's patterns are different then and must not cause false alerts | Guide | Partly covered by the planned pause / travel mode (FR-2.6, Phase 4). Proposal (*team to confirm*): move it to Phase 3 and define how it affects the baseline and the backend's missed-heartbeat check | [FR-2.6](../../specs/requirements.md), [roadmap](../../plan/roadmap.md) | ⏳ |

## Individual contributions this review
| Member | Work done |
|---|---|
| Sri Hasini Chowdhary G | Android app: versioned consent, app-usage intervals, "last moved", activity recognition, daily summary, "My day" timeline, tests (kinsync-android) |
| Nithin Vinayagamoorthy | Backend kept running (kinsync-api), Phase-2 plan, feature map, docs and runbooks (kinsync-docs) |

_(Team: correct or extend if the split was different.)_

## Lessons / notes for next review
- _(fill in after the review)_
