# KinSync — Security & Privacy Design

**Last updated:** 2027-01-01 (last active time built)
**Requirements covered:** NFR-1 (Privacy), NFR-4 (Security), FR-7 (Consent), FR-9 (Last active time)

## 1. Privacy by construction

| Control | Where | Status |
|---|---|---|
| Raw events stored only in on-device Room DB | Android `data/`, `collector/` | ✅ Phase-1 |
| Only derived signals transmitted: heartbeat with the next check-in deadline; since P13 also the last active time | Android `heartbeat/`, `lastactive/`; the API refuses unknown fields | ✅ Phase-3 P5 |
| Only the latest deadline kept, no heartbeat history | `CHECK_INS` in [data-model.md](data-model.md) | ✅ Phase-3 P5 |
| Vacation dates stay on the phone and are deleted after 30 days | Android `vacation/`; [ADR-0007](decisions/0007-phone-computed-check-in-deadline.md) | 🟡 Phase-3 P8, built 2026-12-29 |
| Consent text names what is sent: display name, push token, time of the latest heartbeat, next deadline | Versioned consent, since version 3; the caregiver sees the same facts when entering a name | ✅ Phase-3 P4 |
| Nothing is registered at the backend before the elder opens "My family" and enters a name | Android `pairing/` | ✅ Phase-3 P4 |
| No raw-activity table exists on the backend | [data-model.md](data-model.md) | By design |
| FCM used only as a wake-up relay; minimal push payload (elder name, alert type, time) | api `internal/push.py` | ✅ since 2026-12-29 |
| Collection never starts without consent (also after reboot) | `BootCompletedReceiver` checks onboarding | ✅ Phase-1 |
| Consent re-asked when the list of collected signals changes; new signals start only after it | Versioned consent (`CURRENT_CONSENT_VERSION`), `ConsentState.isConsentCurrent` | 🟡 Phase-2 M1 |
| Monitoring notification always visible (never hidden) | `MonitoringService` | ✅ Phase-1 |

### Last active time: what changes (2027-01-01)

Until P13 no activity time left the phone. Since then one does: when the phone was last used
([ADR-0008](decisions/0008-share-last-active-time.md)).

| Risk | Control | Status |
|---|---|---|
| The elder does not know that the time is shared | Consent version 5 names the time, how often it is sent and who sees it; nothing is sent before the elder agrees | ✅ P13, on both phones 2027-01-01 |
| The elder does not want it | Switch on "My family"; the server deletes the time and alerts keep working | ✅ P13, on both phones 2027-01-01 |
| A caregiver watches the elder all day | The elder sees when each caregiver last checked; at most one check in 5 minutes | ✅ P13, on both phones 2027-01-01 |
| The server learns a daily pattern | Only the newest time is stored, and times are not written to the KinSync log. The server still receives every update | ✅ P11 |
| Old times survive in backups | Backups are readable only on the VM and deleted after 14 days; switching off does not reach into them | Accepted |
| Strangers ask for the time | Only linked caregivers; the same `404` for unknown and unlinked elders | ✅ P11 |
| Google sees the time | The silent push carries no name and no time; the answer goes straight to the server | ✅ P11 |
| Google learns that the elder's phone uses KinSync | The phone needs a push address; the consent text says so. Firebase is not contacted before the elder agrees, and the address is given up when consent is withdrawn | 🟡 P13, built |
| A reporting phone hides an emergency | Separate message that never changes a deadline, a nudge or an alert; covered by tests on both sides | 🟡 P13, built |

## 2. Android client threat notes

- `PACKAGE_USAGE_STATS` and battery-optimization exemption are sensitive, user-visible
  permissions; each onboarding screen explains why before the Settings deep-link (FR-2.2).
- `UnlockEventReceiver` listens only to protected system broadcasts, which no other app can send
  (checked 2026-12-28: a faked unlock is refused).
- Backend base URL validated as `https://` at startup (`BackendConfig.requireHttps`); cleartext
  traffic stays disabled.
- From Phase-3 P4: the backend-issued token is stored encrypted (AES-256-GCM) with a key that never
  leaves the Android Keystore.
- Logs never contain raw activity content or tokens.

## 3. Backend / VM

> Read-only audit 2026-10-04 (no sudo): see
> [vm-provisioning-and-hardening § Audit results](../runbooks/vm-provisioning-and-hardening.md#audit-results-2026-10-04).
> The VM is shared with non-KinSync services, so the firewall allows more than 22/80/443.

| Control | Status |
|---|---|
| TLS everywhere via Caddy + Let's Encrypt | ✅ |
| `ufw` enabled; KinSync needs only 22/80/443 inbound | 🟡 rules not readable without sudo; VM is shared |
| SSH key-only, root login disabled | ✅ |
| `fail2ban` | ✅ |
| unattended-upgrades | ✅ |
| Uvicorn bound to `127.0.0.1:8000` (only Caddy is public) | ✅ |
| PostgreSQL listens on localhost only; port 5432 not opened | ✅ |
| systemd sandboxing (`NoNewPrivileges`, `PrivateTmp`, `ProtectSystem=full`, `ProtectHome`) | ✅ |
| Secrets only in `/opt/kinsync-api/.env` (mode 600), never in git | ✅ |
| Device-bound bearer tokens: 256-bit random, only the SHA-256 hash stored | ✅ since 2026-12-27 |
| Rate limits on registration and pairing-code attempts ([api-contract.md](api-contract.md) §4) | ✅ since 2026-12-27 |
| Pairing codes: 10 minutes, one use, same answer for wrong and expired codes | ✅ since 2026-12-27 |
| Alerts readable only by linked caregivers (`404` otherwise) | ✅ since 2026-12-29 |
| FCM service-account JSON only on the VM (mode 600), never in git | ✅ since 2026-12-29 |
| Nightly `pg_dump` backups (peer auth, no stored password) + tested restore | ✅ since 2026-12-26 — [runbook](../runbooks/postgres-backup-restore.md) |

## 4. Public repositories

All three repos are **public**. Never commit: VM IP address, SSH usernames, passwords, `.env`
files, FCM service-account JSON, keystores, or backup files. Runbooks use placeholders such as
`<admin-user>` and `<vm-ip>`; the real values live with the team, outside git.
