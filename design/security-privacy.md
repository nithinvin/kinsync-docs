# KinSync — Security & Privacy Design

**Last updated:** 2026-12-29
**Requirements covered:** NFR-1 (Privacy), NFR-4 (Security), FR-7 (Consent)

## 1. Privacy by construction

| Control | Where | Status |
|---|---|---|
| Raw events stored only in on-device Room DB | Android `data/`, `collector/` | ✅ Phase-1 |
| Only derived signals (heartbeat + next check-in deadline) transmitted | Android `heartbeat/`; the API refuses unknown fields | ✅ Phase-3 P5 |
| Only the latest deadline kept, no heartbeat history | `CHECK_INS` in [data-model.md](data-model.md) | ✅ Phase-3 P5 |
| Vacation dates stay on the phone and are deleted after 30 days | Android `vacation/`; [ADR-0007](decisions/0007-phone-computed-check-in-deadline.md) | 🟡 Phase-3 P8, built 2026-12-29 |
| Consent text names what is sent: display name, push token, time of the latest heartbeat, next deadline | Versioned consent, since version 3; the caregiver sees the same facts when entering a name | ✅ Phase-3 P4 |
| Nothing is registered at the backend before the elder opens "My family" and enters a name | Android `pairing/` | ✅ Phase-3 P4 |
| No raw-activity table exists on the backend | [data-model.md](data-model.md) | By design |
| FCM used only as a wake-up relay; minimal push payload (elder name, alert type, time) | api `internal/push.py` | ✅ since 2026-12-29 |
| Collection never starts without consent (also after reboot) | `BootCompletedReceiver` checks onboarding | ✅ Phase-1 |
| Consent re-asked when the list of collected signals changes; new signals start only after it | Versioned consent (`CURRENT_CONSENT_VERSION`), `ConsentState.isConsentCurrent` | 🟡 Phase-2 M1 |
| Monitoring notification always visible (never hidden) | `MonitoringService` | ✅ Phase-1 |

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
