# KinSync — Requirements Traceability Matrix

**Last updated:** 2027-01-02 (FR-9 last active time added and on both phones; battery measured twice over 24 h; P5 heartbeat and withdrawal live; P6 nudge built; P7 live, first real push received; P8 vacation mode built; charging events on the demo phone)

Maps every requirement → planned phase → implementing module → evidence (tests / commits) →
status. Update this file whenever a phase's work lands (see [../CLAUDE.md](../CLAUDE.md)).

Status legend: ✅ done · 🟡 partial · ⏳ not started · ➖ deferred / later phase

Repo short names: **api** = [kinsync-api](https://github.com/nithinvin/kinsync-api),
**and** = [kinsync-android](https://github.com/nithinvin/kinsync-android).

## Functional requirements

| ID | Summary | Phase | Module(s) | Evidence | Status |
|---|---|---|---|---|---|
| FR-1.1 | Elder / Caregiver role selection | 3 | and: Onboarding UI | P4 and `7a67fde`: `KinSyncDestinationsTest`, `PairingScreensTest`; two real phones 2026-12-28 | ✅ |
| FR-1.2 | Elder generates pairing code | 3 | and: Pairing UI · api: Pairing Service | api `8548b3d`: `test_pairing.py`; P4 and `7a67fde`: `PairingViewModelsTest`, `PairingScreensTest`; two real phones 2026-12-28 | ✅ |
| FR-1.3 | Caregiver redeems code | 3 | and: Pairing UI · api: Pairing Service | api `8548b3d`: `test_pairing.py`; P4 and `7a67fde`: `PairingViewModelsTest`, `PairingScreensTest`; two real phones 2026-12-28 | ✅ |
| FR-1.4 | ≤3 caregivers per elder | 3 | api: Pairing Service | api `8548b3d`: `test_at_most_three_caregivers` | 🟡 |
| FR-1.5 | Elder views/revokes caregivers | 3–4 | and: Pairing UI · api | — | ⏳ |
| FR-2.1 | Capture unlock / screen on-off | 1 | and: `collector/` | and `64e3b66`; `UnlockEventDaoTest` | ✅ |
| FR-2.2 | UsageStatsManager + rationale | 1 → 2 | and: `permissions/`, Event Collector | and `64e3b66` (permission + rationale); Phase-2 M2: foreground intervals collected every 15 min (`AppUsageIntervalBuilderTest`, `AppUsageCollectorTest`, `AppUsageTotalsTest`, `AppUsageIntervalDaoTest`), and `9e67926` | ✅ |
| FR-2.3 | Coarse motion (Activity Recognition) | 2 | and: `activityrecognition/` (Transition API, receiver), `MonitoringService`, activity permission screen | M4: `ActivityTransitionMapperTest`, `CurrentActivityStatusTest`, `ActivityTransitionRecordDaoTest`, `ActivityRecognitionContentTest`, `MigrationTest` (3 → 4, 1 → 4); and `0d6ccac`; demo-phone walk test passed 2026-10-09 | ✅ |
| FR-2.4 | Raw events stored only on device | 1 | and: `data/` (Room) | and `64e3b66`; M2 app-usage intervals, Room v2 migration (`MigrationTest`), and `9e67926`; M3 movement times, Room v3, and `a52fddd`; M4 activity transitions, Room v4, and `0d6ccac` | 🟡 (unlocks, app usage, movement, activity, charging `78bdd3a`; calls are Nice) |
| FR-2.5 | Transparency log screen | 2 → 4 | and: UI, `summary/`, `timeline/` | Phase-1 debug list; M5 "Your day so far" summary (`UnlockSummaryTest`, `ScreenTimeTest`, `ActivityDurationsTest`, `DailySummaryTest`, `SummaryContentTest`) and `30b3f34`; M6 "My day" timeline (`PhoneSessionsTest`, `ActivityPeriodsTest`, `MovementBurstsTest`, `DayTimelineTest`, `TimelineContentTest`) and `a998296` | ✅ (on-device; family-app view in Phase-4) |
| FR-2.6 | Pause collection | 4 | and: UI, collector | — | ⏳ |
| FR-2.7 | Phone last-moved time (minimal motion check) | 2 | and: `movement/` (significant-motion trigger), `MonitoringService` | M3: `LastMovedStatusTest`, `MovementEventDaoTest`, `MigrationTest` (2 → 3, 1 → 3); and `a52fddd`; demo-phone walk test passed 2026-10-09 | ✅ |
| FR-2.8 | Charging + call-activity signals | 2 → 3 (moved 2026-10-09) | and: `charging/`, `ui/timeline/` | Charging, and `78bdd3a`: `ChargingEventDaoTest`, `ChargingEventReceiverTest`, `DayTimelineTest`; calls not started | 🟡 |
| FR-3.1 | Rolling 14-day baseline | 3 | and: Baseline Engine | and `fd0a3f7`: `UsualDayCalculatorTest`, `UsableDaysTest` | 🟡 |
| FR-3.2 | Descriptive stats, ready after 7 days | 3 | and: Baseline Engine | and `fd0a3f7`: `UsualDayCalculatorTest`, `BaselineUpdaterTest` | 🟡 |
| FR-3.3 | Nightly recompute | 3 | and: Baseline Engine (WorkManager) | and `fd0a3f7`: `BaselineWorkerTest`; first nightly run on the demo phone 2026-12-28 03:31 | ✅ |
| FR-4.1 | Periodic local deviation check | 3 | and: `heartbeat/` (`Nudge`, `NudgePlan`) | P6: `NudgeTest`, `CheckInRulesTest`; demo phone open | 🟡 |
| FR-4.2 | In-app nudge | 3 | and: `heartbeat/`, `ui/home/` | P6: `SystemNudgeNotifierTest`, `SummaryContentTest`; P12: `ElderHomeTest`; demo phone open | 🟡 |
| FR-4.3 | Grace period → missed | 3 | and: `heartbeat/` | P6: `NudgeTest`; demo phone open | 🟡 |
| FR-4.4 | Backend dead-man's switch | 3 | api: `internal/scheduler.py`, `escalation.py` | P7: `test_escalation.py`, `test_scheduler.py`; live test 2026-12-29 | 🟡 |
| FR-4.5 | Push to all caregivers | 3 | api: `internal/escalation.py`, `push.py` | P7: `test_escalation.py`; real push 2026-12-29 to one caregiver | 🟡 |
| FR-4.6 | Alert visible until resolved | 3–4 | api: `internal/alerts.py` · and: `ui/alerts/` | P7: `test_alerts.py`, `test_check_ins.py`, `AlertsContentTest`; caregiver's phone 2026-12-29 | ✅ |
| FR-4.7 | Vacation mode | 3 | and: `vacation/`, `heartbeat/`, `baseline/`, `ui/vacation/` | P8, and `640d8a4`: `CheckInRulesTest`, `HeartbeatSenderTest`, `NudgeTest`, `UsableDaysTest`, `BaselineUpdaterTest`, `VacationPlannerTest`, `VacationContentTest`; demo phone open | 🟡 |
| FR-5.1 | Register push token | 3 | and: `alerts/` · api: `/devices/me/push-token` | P7: `test_devices.py`, `PushTokenSenderTest`; caregiver's phone 2026-12-29 | ✅ |
| FR-5.2 | Minimal-context push | 3 | api: `internal/push.py` | P7: `test_push.py`; real push 2026-12-29 | ✅ |
| FR-5.3 | SMS fallback | later | api | — | ➖ |
| FR-6.1 | Caregiver status view | 4 | and: Caregiver Dashboard | — | ⏳ |
| FR-6.2 | Aggregated trend | 4 | and: Caregiver Dashboard | — | ⏳ |
| FR-6.3 | Acknowledge / resolve | 3–4 | and: `ui/alerts/` · api: `/alerts/{id}/acknowledge` | P7: `test_alerts.py`, `AlertsViewModelTest`, `AlertsContentTest`; caregiver's phone 2026-12-29 | ✅ |
| FR-7.1 | Explicit onboarding consent | 1 → 4 | and: `consent/`, onboarding UI | and `64e3b66`; Phase-2 M1: versioned consent listing every signal, re-asked after upgrade (`ConsentStateTest`, `KinSyncDestinationsTest`, `SharedPreferencesConsentManagerTest`, `ConsentScreenTest`), and `137a3fd`; P4 and `7a67fde`: version 3 also names what is sent; P13: version 5 names the last active time | ✅ (agreed again on the demo phone 2026-12-28) |
| FR-7.2 | Only derived signals leave device | 3 | and: Heartbeat Sync Client · api schema | No raw-activity table ([data-model](../design/data-model.md)); P5: `test_check_ins.py`, `CheckInDeadlineTest`, `HeartbeatSenderTest`; live 2026-12-28 (and `613584e`, api `f64dbc5`); last active time added to the requirement 2027-01-01, not built | 🟡 |
| FR-7.3 | Revoke consent stops & unpairs | 1 → 3 | and: `consent/` · api | and `64e3b66` ("Stop monitoring" stops collection); P5: `test_elder_withdraws_everything`, `PairingRepositoryTest`; live 2026-12-28 (and `613584e`, api `f64dbc5`), withdrawal tried on emulators only | 🟡 |
| FR-8.1–8.4 | Care helper role and daily checklist | 4 | and: UI · api | — | ⏳ |
| FR-9.1 | Hourly last active time | 3 (P11, P13) | and: `lastactive/` · api: `internal/last_active.py` | P11: `test_last_active.py`; P13: `LastPhoneUseTest`, `LastActiveSenderTest`; on both phones 2027-01-01; 19 updates in 24 h on a real phone, 2027-01-02; none while it had no network at night ([phase-3](../plan/phase-3.md) §7i); one night with network open | 🟡 |
| FR-9.2 | Caregiver sees last active time | 3 (P11, P13) | and: `ui/pairing/` · api: `/pairings` | P11: `test_last_active.py`; P13: `KinSyncApiClientTest`, `PairingScreensTest`; both phones 2027-01-01 ([phase-3](../plan/phase-3.md) §7i) | ✅ |
| FR-9.3 | "Check now" | 3 (P11, P13) | and · api: `internal/last_active.py`, `push.py` | P11: `test_last_active.py`, `test_push.py`; P13: `PairingViewModelsTest`; real push on both phones 2027-01-01; phone at rest or closed for hours open | 🟡 |
| FR-9.4 | Elder switches sharing off | 3 (P11, P13) | and: `lastactive/` · api: `internal/last_active.py` | P11: `test_last_active.py`; P13: `LastActiveSenderTest`, `SharedPreferencesSharingStoreTest`; both phones 2027-01-01 ([phase-3](../plan/phase-3.md) §7i) | ✅ |
| FR-9.5 | Elder sees who asked | 3 (P11, P13) | and: `ui/pairing/` · api: `/pairings` | P11: `test_last_active.py`; P13: `PairingScreensTest`; both phones 2027-01-01 ([phase-3](../plan/phase-3.md) §7i) | ✅ |
| FR-9.6 | No effect on deadline, nudge or alert | 3 (P11, P13) | and · api | P11: `test_report_never_touches_the_alerts`; P13: `LastActiveSenderTest` (30 hours of updates); deadline unchanged on the phones 2027-01-01; real alert with updates arriving open | 🟡 |
| FR-9.7 | Only the newest time kept | 3 (P11) | api: `LAST_ACTIVE` | P11: `test_only_the_newest_time_is_kept`; deployed 2027-01-01 | ✅ |

## Non-functional requirements

| ID | Phase | Evidence | Status |
|---|---|---|---|
| NFR-1 Privacy | all | Phase-1: only `GET /health` leaves device (`HealthApiClient`); Phase-2: every new signal (app use, movement, activity) stays in the on-device Room database, nothing new is sent; Phase-3: heartbeat with the next deadline (FR-7.2). Wording changed 2027-01-01 for FR-9 | 🟡 |
| NFR-2 Reliability | 1 → 3 | Foreground service + boot receiver (and `64e3b66`); WorkManager collection + restart after app update (and `9e67926`); restart after an update and after a reboot works on Xiaomi once "Autostart" is allowed (2026-12-28), restart after Android closes the app unproven; scheduler pending | 🟡 |
| NFR-3 Battery | 2 → 4 | 24 h on the demo phone, 2026-12-30: 0.11 % of all processor time, Android estimates 0.12 % of the battery ([phase-3](../plan/phase-3.md) §7h); again with the last active time, 2027-01-02: 0.24 % and 0.42 %; one phone; repeat with pilot users in Phase-4 | 🟡 |
| NFR-4 Security | 1 → | TLS via Caddy, ufw, key-only SSH, fail2ban, unattended-upgrades (VM); HTTPS-only base URL (`BackendConfigTest`); device tokens and rate limits: api `8548b3d`, live since 2026-12-27; token encrypted on the phone (P4, and `7a67fde`, `EncryptedSessionStoreTest`) | 🟡 |
| NFR-5 Compatibility | 1 | `minSdk 26` ([ADR-0003](../design/decisions/0003-android-min-sdk-26.md)) | ✅ |
| NFR-6 Usability | 1 → 4 | Large-text M3 theme (and `64e3b66`) | 🟡 |
| NFR-7 Maintainability | all | api: `tach` module boundaries, `qa_tools/check_sanity.sh`; and: package-per-feature | 🟡 |

## Backend-only Phase-1 items (no FR — infrastructure)

| Item | Evidence | Status |
|---|---|---|
| `GET /health` | api `c480cba`; `tests/test_health.py` | ✅ |
| `GET /health/db` | api `c480cba`, fix `e5f0ca1`; `tests/test_health.py`, `tests/test_database.py` | ✅ |
| systemd + Caddy TLS deploy at `kinsync.ddns.net` | [runbooks](../runbooks/) | ✅ |
| Android → backend `/health` stretch goal | and `64e3b66`; `HealthApiClientTest` | ✅ |
