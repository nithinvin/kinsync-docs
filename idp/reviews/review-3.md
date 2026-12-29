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
| 1 | Implement neck-strain and eye-strain detection, measured from the viewing angle and distance of the phone | Guide | Not planned yet; prepared as a [topic for Review IV](review-4-material/guide-topics.md). We will discuss it with the guide at Review IV and then decide. Points to raise: phone tilt gives only a rough neck estimate, and eye distance needs the front camera, while we answered [Review I](review-1.md) observation 2 with "no cameras" | [phase-3](../../plan/phase-3.md) §3, §6 | ⏳ |
| 2 | Add a caretaker role to the app: a person who looks after the elder's medicine, water, food and nutrition | Guide | Accepted in a smaller version (2026-12-25), named **care helper**: a daily medicine / water / meals checklist in Phase 4; no nutrition analysis or medical advice | [FR-8](../../specs/requirements.md), [roadmap](../../plan/roadmap.md) | ⏳ |
| 3 | Add a vacation mode, because the elder's patterns are different then and must not cause false alerts | Guide | Accepted for Phase 3 (2026-12-25): relaxed check during the vacation, and those days are left out of the baseline. Built 2026-12-29, android `640d8a4` | [phase-3](../../plan/phase-3.md) #10, [FR-4.7](../../specs/requirements.md) | ✅ |

## Individual contributions this review
| Member | Work done |
|---|---|
| Sri Hasini Chowdhary G | Android app: versioned consent, app-usage intervals, "last moved", activity recognition, daily summary, "My day" timeline, tests (kinsync-android) |
| Nithin Vinayagamoorthy | Backend kept running (kinsync-api), Phase-2 plan, feature map, docs and runbooks (kinsync-docs) |

_(Team: correct or extend if the split was different.)_

## Lessons / notes for next review
- _(fill in after the review)_
