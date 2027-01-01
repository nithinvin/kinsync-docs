# KinSync — API Contract (kinsync-api ↔ kinsync-android)

**Base URL (production):** `https://kinsync.ddns.net`
**Last updated:** 2027-01-01 (last active time built, not deployed yet)

This is the single source of truth for the HTTP interface between the two code repos. Change
this file **first**, in the same phase, before changing either implementation. FastAPI's live
OpenAPI schema (`/docs`, `/openapi.json`) must agree with this file.

## 1. Conventions

- HTTPS only (Caddy terminates TLS). Clients must refuse `http://` base URLs.
- JSON request/response bodies, UTF-8.
- Errors use FastAPI's default shape: `{"detail": "<message>"}` with an appropriate status code.
  Validation errors (`422`) carry FastAPI's list of field errors in `detail`.
- Times are ISO 8601 in UTC, e.g. `2027-01-20T03:15:00Z`. IDs are UUIDs.
- Unknown request fields are rejected with `422`, so raw data cannot slip in unnoticed.
- Auth (Phase-3 onward): `Authorization: Bearer <device-token>` issued by `/devices/register`.
- Payloads must never carry raw activity data (NFR-1). Only derived signals. The last active time is the
  only activity time in this API ([ADR-0008](decisions/0008-share-last-active-time.md)).

## 2. Endpoints

| Method | Path | Purpose | Phase | Status |
|---|---|---|---|---|
| GET | `/health` | Liveness check | 1 | ✅ live |
| GET | `/health/db` | Confirms DB connectivity | 1 | ✅ live |
| POST | `/devices/register` | Create a profile for this phone and issue its token | 3 | ✅ live |
| PUT | `/devices/me/push-token` | Store or replace the FCM token | 3 | ✅ live |
| DELETE | `/devices/me` | Withdraw: delete the profile and everything linked to it | 3 | ✅ live |
| POST | `/pair` | Elder requests a pairing code | 3 | ✅ live |
| POST | `/pair/redeem` | Caregiver redeems a pairing code | 3 | ✅ live |
| GET | `/pairings` | List the profiles linked to the caller | 3 | ✅ live |
| POST | `/heartbeat` | Elder app reports activity and the next deadline | 3 | ✅ live |
| PUT | `/last-active` | Elder app reports when the phone was last used | 3 | 🟡 built, not deployed |
| DELETE | `/last-active` | Elder switches sharing off | 3 | 🟡 built, not deployed |
| POST | `/last-active/{elder_id}/check` | Caregiver asks the elder's phone for the current time | 3 | 🟡 built, not deployed |
| GET | `/alerts` | Caregiver lists alerts for their linked elder(s) | 3 | ✅ live |
| GET | `/alerts/{id}` | Alert detail | 3 | ✅ live |
| POST | `/alerts/{id}/acknowledge` | Caregiver resolves an alert | 3 | ✅ live |

## 3. Implemented endpoint details

### `GET /health`
- Auth: none.
- `200 OK` → `{"status": "ok"}` whenever the process is running.
- Used by: Android `HealthApiClient` on app launch (Phase-1 stretch goal); runbooks.

### `GET /health/db`
- Auth: none.
- Runs `SELECT 1` against PostgreSQL.
- `200 OK` → `{"status": "ok"}`
- `503 Service Unavailable` → `{"detail": "Database unreachable"}` (cause logged server-side, never
  returned to the client).

## 4. Phase-3 endpoint details (implementation status in §2)

Errors shared by all endpoints below except `/devices/register`:

| Status | When |
|---|---|
| `401` | Token missing, unknown or deleted |
| `403` | The caller's role may not use this endpoint |
| `422` | Body missing, malformed or outside the stated limits |

Rate limits answer `429` with a `Retry-After` header in seconds.

### `POST /devices/register`
- Auth: none. Limit: 10 per hour per IP address.
- One app install is one profile with one role. Registering again creates a new profile.
- Request: `role` is `elder` or `caregiver`; `display_name` is 1–50 characters after trimming,
  without control characters; `fcm_token` is optional, at most 4096 printable ASCII characters
  without spaces.
  ```json
  {"role": "elder", "display_name": "Amma", "fcm_token": null}
  ```
- `201 Created`. The token is returned only here; the backend keeps only its hash.
  ```json
  {"profile_id": "<uuid>", "role": "elder", "token": "<device-token>"}
  ```

### `PUT /devices/me/push-token`
- Auth: any role. Request: `{"fcm_token": "<token>"}` → `204 No Content`.
- Called whenever Firebase issues a new token. Limits for `fcm_token` as in `/devices/register`, but
  it is required.
- From P13 the elder's app calls it too, so that it can receive a check (§5).

### `DELETE /devices/me`
- Auth: any role. `204 No Content`.
- Elder: deletes the profile, pairings, pairing code, pending deadline and alerts (FR-7.3). No alert
  can follow. Caregiver: deletes the profile and its pairings.
- A repeated call gets `401`, because the token no longer exists. The app treats that as success.

### `POST /pair`
- Auth: elder. No body. A new code replaces the previous one.
- `201 Created` → `{"code": "042917", "expires_at": "2027-01-20T03:25:00Z"}` (six digits as a
  string, valid for 10 minutes, one use).
- `409 Conflict` if three caregivers are already linked (FR-1.4).
- `503 Service Unavailable` if no unused code was found (very unlikely); the app can try again.

### `POST /pair/redeem`
- Auth: caregiver. Limit: 5 failed attempts per 15 minutes per profile, 20 per IP address.
- Request: `{"code": "042917"}`
- `200 OK` → `{"pairing_id": "<uuid>", "elder": {"id": "<uuid>", "display_name": "Amma"}}`
- `404 Not Found` if the code is wrong, used or expired (same answer for all three).
- `409 Conflict` if the elder already has three caregivers. If this caregiver is already linked,
  the existing pairing is returned with `200`.

### `GET /pairings`
- Auth: any role. An elder gets their caregivers, a caregiver gets their elders.
- `200 OK`
  ```json
  {"pairings": [{"id": "<uuid>", "profile": {"id": "<uuid>", "display_name": "Priya"},
                 "paired_at": "2027-01-20T03:16:00Z",
                 "last_active": {"at": "2027-01-21T08:35:00Z", "reported_at": "2027-01-21T09:02:10Z"},
                 "last_checked_at": "2027-01-21T08:40:00Z"}]}
  ```
- `last_active` and `last_checked_at` are added in P11. Older apps ignore them.
- `last_active` is given to caregivers only; for an elder it is always `null`. It is also `null` if the
  elder has switched sharing off or has not reported yet. `at` is when the phone was last used,
  `reported_at` when it last sent an update.
- `last_checked_at` is when the caregiver of this pairing last asked for a check, or `null`. The elder's app
  shows it (FR-9.5).

### `POST /heartbeat`
- Auth: elder. Sent only after real activity; rules in
  [ADR-0007](decisions/0007-phone-computed-check-in-deadline.md).
- Request: `sequence` is a positive integer (64 bits) that grows with every attempt of this install.
  `next_deadline_at` needs a time zone.
  ```json
  {"sequence": 17, "next_deadline_at": "2027-01-21T03:15:00Z"}
  ```
- `204 No Content`. A `sequence` equal to or lower than the stored one is ignored and also gets
  `204`, so retries and late deliveries are harmless.
- `422` if the deadline is not in the future or is more than 72 hours away.
- The app calculates the deadline again before each retry and never sends an outdated one.
- If the elder has an open alert, its `activity_resumed_at` is set. The alert stays open (FR-4.6).

### `PUT /last-active`
- Auth: elder. Sent about once an hour and as the answer to a check; rules in
  [ADR-0008](decisions/0008-share-last-active-time.md).
- Request: `last_active_at` needs a time zone.
  ```json
  {"last_active_at": "2027-01-21T08:35:00Z"}
  ```
- `204 No Content`. The server stores the time of receipt as `reported_at`. A `last_active_at` earlier than
  the stored one does not replace it, so late deliveries are harmless.
- `422` if the time is more than 5 minutes in the future or more than a year old. A smaller difference between the clocks is
  accepted and stored as the present time.
- It never changes the check-in deadline or an alert (FR-9.6).

### `DELETE /last-active`
- Auth: elder. No body. Deletes the stored time. `204 No Content`, also if there is none.
- There is no separate "off" setting on the server: the next `PUT` stores a time again. The app therefore
  sends nothing while sharing is off, and waits for an update in progress before it calls this.

### `POST /last-active/{elder_id}/check`
- Auth: caregiver. No body. Sends the silent push of §5 to the elder's phone and notes the time in
  `last_checked_at` of this pairing.
- `202 Accepted` → `{"requested_at": "2027-01-21T08:40:00Z"}`. This means that the push was handed to
  FCM, not that the phone has answered.
- The app then calls `GET /pairings` every 3 seconds for at most 30 seconds. The phone has answered once
  `reported_at` is not earlier than `requested_at`.
- `404 Not Found` if the elder does not exist or is not linked to the caller.
- `409 Conflict` if no time is shared, or the elder's phone has no push address.
- `429 Too Many Requests` with `Retry-After` if any caregiver has asked for this elder in the last 5
  minutes. The app then shows the stored time.
- `503 Service Unavailable` if FCM did not accept the push. The attempt still counts for the limit.

### `GET /alerts`
- Auth: caregiver. Query: `status` = `open` (default), `resolved` or `all`.
- `200 OK`, newest first, at most 50. Only elders linked to the caller are included.
  ```json
  {"alerts": [{"id": "<uuid>",
               "elder": {"id": "<uuid>", "display_name": "Amma"},
               "alert_type": "no_activity",
               "status": "open",
               "created_at": "2027-01-21T03:15:40Z",
               "activity_resumed_at": null,
               "resolved_at": null,
               "resolved_by": null}]}
  ```
- `resolved_by` is the display name of the caregiver who resolved it.

### `GET /alerts/{id}`
- Auth: caregiver. `200 OK` → one alert object as above.
- `404 Not Found` if it does not exist or belongs to an elder who is not linked to the caller.

### `POST /alerts/{id}/acknowledge`
- Auth: caregiver. No body. Resolves the alert for all caregivers.
- `200 OK` → the alert object. If it is already resolved, it is returned unchanged.
- `404 Not Found` as above.

## 5. Push messages

### Alert (backend → FCM → caregiver phone)

Sent once per alert to each linked caregiver, with high priority (FR-5.2).

| Part | Content |
|---|---|
| Title | `No sign of activity from Amma` |
| Body | `KinSync expected activity by now. Please check on them.` |
| Data | `alert_id`, `alert_type` = `no_activity`, `created_at` (all strings) |
| Android channel | `family_alerts`; the app must create it before the first push |
| Android tag | The `alert_id`, so a push that arrives twice shows only one notification |

The app opens the caregiver screen, which loads all open and resolved alerts from the API. It uses
`alert_id` to replace or remove the notification of that alert.

A failed push is tried again after 1, 2, 4, 8, 15, 30, 60, 120 and 240 minutes, so at most 10 times
over about 8 hours. It is no longer tried once the alert is resolved or the elder is active again; the
alert itself stays in `GET /alerts`. A caregiver without a push token gets the push as soon as the app
sends one, under the same conditions.

### Check (backend → FCM → elder's phone), from P11

Sent once for each accepted `POST /last-active/{elder_id}/check`. It is not repeated.

| Part | Content |
|---|---|
| Title, body | None: the phone shows nothing and makes no sound |
| Data | `type` = `last_active_request`; no name and no time |
| Priority | High, so that it reaches a phone at rest |
| Lifetime | 5 minutes; FCM then drops it |

The elder's app answers with `PUT /last-active`. It ignores the push if the elder has not agreed to the
current consent text, has switched sharing off, or is withdrawing.
