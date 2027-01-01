# KinSync — Key Flows

**Version:** 0.3 (pairing, escalation and alert flows updated for Phase-3, 2026-12-25; last active time added 2027-01-01)

## 1. Pairing (FR-1, Phase-3)

```mermaid
sequenceDiagram
    participant E as Elder App
    participant A as API (FastAPI)
    participant C as Caregiver App

    E->>A: POST /devices/register {role: elder}
    A-->>E: device token
    C->>A: POST /devices/register {role: caregiver, fcm_token}
    A-->>C: device token
    E->>A: POST /pair
    A-->>E: 6-digit pairing code (expires in 10 min)
    Note over E,C: Elder reads the code to the caregiver
    C->>A: POST /pair/redeem {code}
    A->>A: Check code and limit of three, create pairing, delete code
    A-->>C: Pairing confirmed + elder's name
    E->>A: GET /pairings (while the code screen is open)
    A-->>E: Linked caregivers
```

## 2. Heartbeat & Dead-Man's-Switch Escalation (FR-4, Phase-3)

Deadline rules: [ADR-0007](decisions/0007-phone-computed-check-in-deadline.md).

```mermaid
sequenceDiagram
    participant D as Elder App
    participant A as API
    participant S as Scheduler (in the API process)
    participant F as FCM
    participant C as Caregiver App

    D->>D: First unlock of the day, work out next deadline
    D->>A: POST /heartbeat {sequence, next_deadline_at}
    A->>A: Replace the stored deadline
    opt next window ends without activity
        D->>D: Nudge "Everything OK? Tap to confirm"
        Note over D: A tap or an unlock within 30 min sends a heartbeat
    end
    loop every minute
        S->>S: Find deadlines that have passed
        opt deadline passed and no alert for it yet
            S->>S: Create alert (status = open)
            S->>F: Push to each linked caregiver
            F->>C: Push notification
        end
        S->>F: Try failed pushes again
    end
    C->>A: GET /alerts?status=open, then resolved
    A-->>C: Alerts of all linked elders
    C->>A: POST /alerts/{id}/acknowledge
```

- The scheduler waits 15 minutes after a service start before creating alerts, so phones can deliver
  heartbeats that failed while the backend was down. After a longer outage a false alert is still
  possible.
- A push is tried at most 10 times, with growing pauses
  ([api-contract.md](api-contract.md) §5). A token that FCM reports as unregistered is
  deleted. The alert is always visible in the caregiver app, even if the push fails.
- A push that has not been delivered is dropped once the alert is resolved or the elder is active
  again, because "no sign of activity" would then be wrong.

## 3. Alert Lifecycle

The nudge happens only on the phone; the backend does not know about it.

```mermaid
stateDiagram-v2
    state "On the elder's phone" as Phone {
        [*] --> Normal
        Normal --> NudgeShown: window ends without activity
        NudgeShown --> Normal: tap or unlock
        NudgeShown --> Missed: 30 min grace period ends
        Missed --> Normal: any later activity
    }
    state "On the backend" as Backend {
        [*] --> Waiting
        Waiting --> Waiting: heartbeat moves the deadline
        Waiting --> Open: deadline passes
        Open --> Open: activity resumes (time is noted)
        Open --> Resolved: a caregiver acknowledges
        Resolved --> Waiting: next heartbeat
    }
```

## 3a. Vacation mode (FR-4.7, Phase-3)

```mermaid
flowchart TD
    A["Elder is active: unlock, nudge tap or vacation setting"] --> B{"Baseline ready?"}
    B -- no --> N["Send nothing; show that protection has not started"]
    B -- yes --> C{"Is the next day a vacation day?"}
    C -- no --> D["Deadline: end of tomorrow's usual window + 45 min"]
    C -- yes --> E["Deadline: now + 27 h 45 min"]
    D --> F["Send heartbeat (first activity of the day)"]
    E --> G["Send heartbeat (first activity of the day, then at most every 3 h)"]
```

A tap on the nudge or the vacation settings is always sent at once. The backend sees only a later
deadline and is not told about the vacation. If the heartbeat cannot be delivered, the app shows
that the change has not reached the server yet.

Activity within the 3 hours is not sent, but the phone remembers it: the question to the elder comes 24 h
after the last real activity. On the last vacation day the next day is a normal one, so the first
activity of that day brings the usual window back without any tap.

## 3b. Withdrawing consent (FR-7.3, Phase-3)

```mermaid
sequenceDiagram
    participant E as Elder App
    participant A as API

    E->>E: Stop collection at once
    E->>A: DELETE /devices/me
    alt delivered
        A->>A: Delete profile, pairings, deadline, alerts
        A-->>E: 204
        E->>E: Delete device token
    else no network
        E->>E: Keep token, warn the elder, try again later
    end
```

Until the call succeeds the old deadline is still active and could cause one alert.

## 3c. Last active time (FR-9, Phase-3 P11 to P13)

Rules: [ADR-0008](decisions/0008-share-last-active-time.md). Nothing in this flow changes a deadline or an
alert.

```mermaid
sequenceDiagram
    participant E as Elder App
    participant A as API
    participant F as FCM
    participant C as Caregiver App

    loop about every hour
        E->>A: PUT /last-active {last_active_at}
        A->>A: Keep the newest time, note when it was reported
    end
    C->>A: GET /pairings
    A-->>C: Last active time and time of the last report
    opt caregiver taps "Check now"
        C->>A: POST /last-active/{elder_id}/check
        A->>A: Linked? Shared? Last check more than 5 min ago?
        A->>F: Silent push to the elder's phone
        A-->>C: 202 {requested_at}
        F->>E: Push without text or sound
        E->>A: PUT /last-active {last_active_at}
        loop every 3 s, at most 30 s
            C->>A: GET /pairings
        end
        alt reported since the request
            C->>C: Show the new time, "checked just now"
        else no answer
            C->>C: "Phone did not answer", keep the last known time
        end
    end
    opt elder switches sharing off
        E->>A: DELETE /last-active
        A->>A: Delete the time
    end
```

- The phone answers only if the elder has agreed to the current consent text and sharing is on.
- If the phone is offline when the elder switches sharing off, the app stops sending at once and repeats
  the deletion as soon as there is a network. Until then the family can still see the old time, and the app
  says so.

## 4. Android onboarding (Phase-1, role selection added in Phase-3)

Role selection. Caregiver: name → caregiver screen. Elder: consent → usage-access rationale (Settings deep-link) → battery-optimization allowlist
(+ `POST_NOTIFICATIONS` on API 33+) → main page ("My family"; before Phase-3 P12 "Your day so far"). Each permission screen re-checks its
permission on `ON_RESUME`. Details: kinsync-android
[`docs/design.md`](https://github.com/nithinvin/kinsync-android/blob/main/docs/design.md).
