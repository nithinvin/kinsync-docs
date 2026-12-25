# KinSync — Acceptance Criteria (key flows)

**Version:** 0.1 (content as presented at Review 2; reorganized 2026-10-04)
**Requirements:** [requirements.md](requirements.md)

Written as Given/When/Then so each one maps to a test (see [traceability.md](traceability.md)).

---

## AC-1 Pairing (FR-1.2, FR-1.3)
- *Given* an elder has generated a pairing code, *when* a caregiver enters that code within its
  validity window, *then* the caregiver's app is linked to the elder's profile and both apps
  reflect the new pairing.

## AC-2 Baseline readiness (FR-3.2)
- *Given* fewer than 7 days of collected data, *when* the deviation detector runs, *then* it shall
  take no action (baseline not yet ready).
- *Given* 7 or more days of collected data, *when* the deviation detector runs, *then* it shall
  compare today's activity against the computed baseline.

## AC-3 Nudge before escalation (FR-4.2, FR-4.3)
- *Given* the elder's expected check-in window has passed with no detected activity, *when* the
  deviation detector runs, *then* the elder shall receive an in-app nudge before any family
  notification is sent.

## AC-4 Dead-man's-switch escalation (FR-4.4, FR-4.5, NFR-2)
- *Given* no heartbeat has been received by the backend within an elder's expected window, *when*
  the scheduler runs its periodic check, *then* an alert shall be created and all linked
  caregivers notified — regardless of whether the elder's device is reachable at that moment.

## AC-5 Consent revocation (FR-7.3)
- *Given* an elder revokes consent, *when* the revocation is confirmed, *then* all local collection
  shall stop immediately and all caregiver pairings shall be removed.
- *Given* consent has been revoked and the backend has confirmed it, *when* the old deadline passes,
  *then* no alert shall be created.

## AC-6 Vacation mode (FR-4.7)
- *Given* vacation mode is on, *when* the elder's usual check-in window passes without activity but
  the relaxed limit has not, *then* no nudge and no alert shall be sent.
- *Given* vacation mode is on, *when* no activity is received within the relaxed limit and grace
  period, *then* all linked caregivers shall be notified.
- *Given* a vacation has ended, *when* the baseline is next computed, *then* the vacation days shall
  not be part of it and the usual check-in window shall apply again.

## AC-7 Heartbeat means activity (FR-4.4, FR-7.2)
- *Given* the elder's phone is on and connected but not used, *when* the deadline passes, *then* an
  alert shall be created; background work alone shall not send a heartbeat.
- *Given* the baseline is not ready, *when* the elder uses the phone, *then* no heartbeat shall be
  sent and the app shall say that protection has not started.
- *Given* a heartbeat is sent, *when* its content is inspected, *then* it shall contain only a
  sequence number and the next deadline.

## AC-8 One alert per missed deadline (FR-4.5, FR-4.6)
- *Given* an alert exists for a missed deadline, *when* the scheduler runs again or the service
  restarts, *then* no second alert shall be created for that deadline.
- *Given* an open alert, *when* the elder becomes active again, *then* the alert shall stay open and
  show that activity has resumed, until a caregiver resolves it.
- *Given* a caregiver who is not linked to the elder, *when* they request the alert, *then* the
  backend shall answer as if it did not exist.
