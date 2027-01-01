# KinSync — Data Model

**Version:** 0.3 (Phase-3 schema specified 2026-12-25; retry time added 2026-12-29; last active time added 2027-01-01)

## 1. Backend (PostgreSQL) — target schema

Created by the first Alembic migration in kinsync-api (`migrations/versions/0001_phase_3_schema.py`,
run on the VM on 2026-12-27). Migration `0002_push_retry_time.py` adds
`alert_deliveries.next_attempt_at` (P7). Migration `0003_last_active.py` adds `last_active` and
`pairings.last_checked_at` (P11, run on the VM on 2027-01-01).

```mermaid
erDiagram
    PROFILES ||--o| DEVICES : "signs in with"
    PROFILES ||--o| PAIRING_CODES : "elder shows"
    PROFILES ||--o{ PAIRINGS : "elder or caregiver in"
    PROFILES ||--o| CHECK_INS : "elder has latest"
    PROFILES ||--o| LAST_ACTIVE : "elder shares"
    PROFILES ||--o{ ALERTS : "elder has"
    ALERTS ||--o{ ALERT_DELIVERIES : "is pushed as"
    PROFILES ||--o{ ALERT_DELIVERIES : "caregiver gets"

    PROFILES {
        uuid id PK
        string role
        string display_name
        datetime created_at
    }
    DEVICES {
        uuid id PK
        uuid profile_id FK
        string token_hash
        string fcm_token
        datetime created_at
    }
    PAIRING_CODES {
        uuid elder_id PK
        string code
        datetime expires_at
    }
    PAIRINGS {
        uuid id PK
        uuid elder_id FK
        uuid caregiver_id FK
        datetime paired_at
        datetime last_checked_at
    }
    CHECK_INS {
        uuid elder_id PK
        bigint sequence
        datetime next_deadline_at
        datetime received_at
    }
    LAST_ACTIVE {
        uuid elder_id PK
        datetime last_active_at
        datetime reported_at
    }
    ALERTS {
        uuid id PK
        uuid elder_id FK
        string alert_type
        string status
        datetime missed_deadline_at
        datetime created_at
        datetime activity_resumed_at
        datetime resolved_at
        uuid resolved_by FK
    }
    ALERT_DELIVERIES {
        uuid alert_id PK
        uuid caregiver_id PK
        int attempts
        datetime next_attempt_at
        datetime sent_at
    }
```

| Rule | How it is enforced |
|---|---|
| One device per profile, unique tokens | Unique `devices.profile_id`, unique `devices.token_hash` (SHA-256 of a 256-bit random token) |
| A code belongs to one elder and works once | `elder_id` is the key, unique `code`; the row is deleted when used |
| No duplicate pairing | Unique (`elder_id`, `caregiver_id`) |
| At most three caregivers | Checked while the elder's profile row is locked |
| One alert per missed deadline | Unique (`elder_id`, `missed_deadline_at`) |
| Only the newest last active time | `elder_id` is the key of `last_active`. No row means that nothing is shared |
| At most one check per elder in 5 minutes | Newest `last_checked_at` of the elder's pairings, read while the elder's profile row is locked |
| Scheduler queries stay fast | Indexes on `check_ins.next_deadline_at` and `alert_deliveries.next_attempt_at` |
| A push is tried at most 10 times | `attempts` is counted before each try; `next_attempt_at` is empty once the push was sent or given up |
| Withdrawing removes everything | Foreign keys to `profiles` use `ON DELETE CASCADE`; `alerts.resolved_by` uses `SET NULL` |

**Changes from the version shown at Review II:**
- `ELDERS` and `CAREGIVERS` became `PROFILES` with a role. Devices now have a real foreign key, and
  the care helper (FR-8) can be added as another role.
- `HEARTBEATS` became `CHECK_INS` with **only the latest** deadline per elder. A history would show
  when the elder gets up every day.
- The caregiver's phone number is gone; it is needed only for SMS (FR-5.3, later).
- `ALERT_DELIVERIES` is new, so a failed push is tried again.

Note the deliberate omission of any raw-activity table on the backend — this is the
schema-level enforcement of the privacy principle (NFR-1, FR-7.2). `LAST_ACTIVE` holds one time per elder
and no history; the nightly backups keep older copies for 14 days
([ADR-0008](decisions/0008-share-last-active-time.md)).

## 2. Android (Room, on-device only)

| Entity (table) | Fields | Since | DB version |
|---|---|---|---|
| `UnlockEvent` (`unlock_events`) | `eventType` (`UnlockEventType`), `timestampEpochMillis` | Phase-1 | 1 |
| `AppUsageInterval` (`app_usage_intervals`) | `packageName`, `startEpochMillis`, `endEpochMillis`; unique on (`packageName`, `startEpochMillis`) | Phase-2 M2 | 2 |
| `MovementEvent` (`movement_events`) | `timestampEpochMillis` (significant-motion trigger; time only) | Phase-2 M3 | 3 |
| `ActivityTransitionRecord` (`activity_transitions`) | `activity` (`STILL` / `WALKING` / `IN_VEHICLE`), `kind` (`ENTER` / `EXIT`), `timestampEpochMillis`; unique on (`activity`, `kind`, `timestampEpochMillis`) | Phase-2 M4 | 4 |
| `Baseline` (`baseline`), one row | `computedAtEpochMillis`, `usableDayCount`, and once 7 days are usable: `firstUnlockMinute`, `firstUnlockSpreadMinutes`, `windowStartMinute`, `windowEndMinute`, `unlockCount`, `activeHours`; minutes count from 03:00 | Phase-3 P3 | 5 |
| `VacationPeriod` (`vacation_periods`) | `firstDay`, `lastDay` (dates, both included; days run from 03:00 to 03:00); deleted once older than the 30-day look-back | Phase-3 P8 | 6 |
| `ChargingEvent` (`charging_events`) | `eventType` (`STARTED` / `STOPPED`), `timestampEpochMillis`; no battery level, no kind of charger | Phase-3 | 7 |

Each version step is a real migration that keeps earlier data (kinsync-android
`data/Migrations.kt`); exported schemas live in kinsync-android `app/schemas/`. The summary
(M5) and the timeline (M6) only read these tables, so version 4 is the Phase-2 schema.

Planned for Phase-3 (Nice, moved from Phase-2 on 2026-10-09):
call events (times/counts only) — all on-device only; app names never leave the phone (NFR-1).
Exact entities are recorded here when implemented.

The device token is kept in encrypted storage, not in Room. The switch for sharing the last active time (P13)
is kept in the app's preferences. The time itself is worked out from the unlock events and needs no new table.
