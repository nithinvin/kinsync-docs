# KinSync — System Architecture

**Version:** 0.2 (last active time added 2027-01-01; 0.1 was presented at Review 2)
**Requirements:** [../specs/requirements.md](../specs/requirements.md)
· **Related:** [tech-stack.md](tech-stack.md) · [data-model.md](data-model.md) ·
[api-contract.md](api-contract.md) · [flows.md](flows.md) · [security-privacy.md](security-privacy.md)
· [decisions/](decisions/)

---

## 1. Guiding Principles

1. **Privacy by construction, not by policy.** Raw activity data (unlock times, app names,
   motion) never leaves the elder's device. Only derived, minimal signals are transmitted: a
   heartbeat with the next check-in deadline and, unless the elder switches it off, one last active
   time ([ADR-0008](decisions/0008-share-last-active-time.md)).
2. **Dead-man's switch, not self-reporting.** The backend — not the elder's phone — owns the
   decision of when to escalate, because the phone itself may be the thing that's failed (dead
   battery, no signal, an unresponsive user).
3. **Ask before alarming.** The elder always gets a chance to say "I'm fine" before family is
   notified.
4. **Own the stack to learn the stack.** The backend is deliberately self-hosted on a Hetzner VM
   rather than built on a managed BaaS, so the team gains real experience with API design,
   databases, scheduling, and Linux server administration
   ([ADR-0001](decisions/0001-self-hosted-backend.md)).

## 2. System Context

```mermaid
flowchart LR
    subgraph Elder["Elder's Phone (on-device)"]
        EC["Event Collector\n(unlocks, app usage, motion)"]
        BE["Baseline Engine\n(rolling statistics)"]
        DD["Deviation Detector\n(alarm at window end)"]
        EC --> BE --> DD
    end

    subgraph VM["Hetzner VM — self-hosted backend (Ubuntu 26.04)"]
        API["API Layer\nFastAPI behind Caddy (TLS)"]
        DB[("PostgreSQL")]
        SCH["Scheduler\nDead-man's-switch job"]
        API --> DB
        SCH --> DB
        SCH --> API
    end

    FCM([Google FCM\npush relay only])

    subgraph Family["Caregiver's Phone"]
        FUI["Caregiver App"]
    end

    DD -- "heartbeat + next deadline" --> API
    EC -- "last active time (hourly, on request)" --> API
    SCH -- "escalation trigger" --> FCM
    FCM -- "push notification" --> FUI
    API -- "check requested by family" --> FCM
    FCM -- "silent push" --> EC
    FUI -- "alerts, last active time, check now" --> API
```

**Why this shape:** the elder's phone does all the "understanding" of what's normal for that
person (privacy-sensitive work stays local). The backend only ever sees a thin, derived summary,
but is still able to independently decide "this elder has gone quiet" because it tracks
the next *expected* sign of activity, not raw behavior
([ADR-0007](decisions/0007-phone-computed-check-in-deadline.md)). FCM is used purely as Google's mechanism for waking a
sleeping Android device. The alert push carries only the elder's display name, the alert type and
the time, and it passes through Google's servers. The silent push that asks for the last active time carries
no personal data. The last active time never influences the scheduler.

## 3. Repositories

| Repo | Contents | Repo-local docs |
|---|---|---|
| [kinsync-api](https://github.com/nithinvin/kinsync-api) | FastAPI backend, deploy configs (`deploy/`) | `README.md`, `docs/development.md`, `docs/design.md` |
| [kinsync-android](https://github.com/nithinvin/kinsync-android) | Kotlin Android app (Elder + Caregiver modes) | `README.md`, `docs/setup.md`, `docs/design.md`, `docs/build-and-install.md` |
| [kinsync-docs](https://github.com/nithinvin/kinsync-docs) | This repo: specs, design, plan, runbooks, IDP material | — |

The **contract between the two code repos** is [api-contract.md](api-contract.md). Any change to
an endpoint is made there first, then implemented in both repos.

## 4. Components & Modules

Each module is tagged with the phase it's first introduced in (see
[../plan/roadmap.md](../plan/roadmap.md)). Status of each lives in
[../specs/traceability.md](../specs/traceability.md).

### 4.1 Android App

| Module | Responsibility | Phase |
|---|---|---|
| **Onboarding & Consent UI** | Role selection (Elder/Caregiver), plain-language consent screen, permission rationale | Phase 1 (basic) → refined Phase 4 |
| **Event Collector** | `BroadcastReceiver` for unlock/screen events, `UsageStatsManager` queries, last-moved (significant motion), Activity Recognition, charging + call events | Phase 1 (unlock events) → Phase 2 (usage, motion, activity, charging, calls) |
| **Local Storage** | Room database for raw events, on-device only | Phase 1 |
| **Baseline Engine** | Rolling statistics over the local event log | Phase 3 |
| **Deviation Detector** | Alarm at the end of the usual window; asks the elder, and again after the grace period | Phase 3 |
| **Heartbeat Sync Client** | Sends heartbeat + next check-in deadline to backend | Phase 3 |
| **Last Active Client** | Works out when the phone was last used, sends it about every hour and answers checks; switch for the elder | Phase 3 (P13) |
| **Pairing UI** | Generate/redeem pairing codes | Phase 3 |
| **Activity Views** | "My day" timeline + daily summary of collected signals (on-device only) | Phase 2 |
| **Caregiver Dashboard UI** | Status view, activity trend, acknowledge/resolve alerts | Phase 4 |

Current package layout: see kinsync-android
[`docs/design.md`](https://github.com/nithinvin/kinsync-android/blob/main/docs/design.md).

### 4.2 Backend (Hetzner VM)

| Module | Responsibility | Phase |
|---|---|---|
| **API Layer** | FastAPI routers behind Caddy; starts as a bare health-check | Phase 1 (health check) → grows each phase |
| **Data Layer** | SQLAlchemy models + Alembic migrations against PostgreSQL | Phase 1 (connectivity only) → Phase 3 (real schema) |
| **Auth** | Device-bound bearer token issuance/validation | Phase 3 |
| **Pairing Service** | Pairing-code generation/redemption logic | Phase 3 |
| **Last Active Service** | Keeps the newest last active time, accepts checks and sends the silent push | Phase 3 (P11) |
| **Scheduler (dead-man's switch)** | Periodic job finding check-in deadlines that have passed | Phase 3 |
| **Notification Service** | FCM Admin SDK wrapper, sends escalation pushes | Phase 3 |
| **Ops/Deployment** | systemd units, Caddy config, firewall, backups | Phase 1 (minimal) → hardened through later phases |

Current module layout: see kinsync-api
[`docs/design.md`](https://github.com/nithinvin/kinsync-api/blob/main/docs/design.md).

## 5. Deployment View

```mermaid
flowchart TB
    DNS["kinsync.ddns.net\n(noip.com dynamic DNS)"]
    subgraph Hetzner["Hetzner VM (Ubuntu 26.04)"]
        Caddy["Caddy\n:443 reverse proxy + TLS"]
        Uvicorn["Uvicorn / FastAPI app\n(systemd: kinsync-api.service)\n127.0.0.1:8000"]
        PG[("PostgreSQL\n(systemd, localhost only)")]
        APS["APScheduler job\n(in-process, Phase 3)"]
        UFW["ufw firewall\n22 / 80 / 443 only"]
        Caddy --> Uvicorn
        Uvicorn --> PG
        APS --> PG
        APS --> Uvicorn
    end
    Internet((Internet)) -- HTTPS --> Caddy
    DNS -. resolves to VM public IP .- Caddy
```

Operating procedures: [../runbooks/](../runbooks/).
