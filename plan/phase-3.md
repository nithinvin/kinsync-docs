# Phase-3 — Baseline, Escalation & Vacation Mode (Review IV)

**Review:** Review IV, guide, 25–29 Jan 2027 (15 marks)
**Status:** 🟡 P0 to P8 built, live on the VM and both phones; P10 to P14 (new home screens, last active time) added 2027-01-01, then P9 (run-through and tag). Open checks are listed in §4
**Owners:** backend — Nithin · Android app — Sri Hasini
**Demoed commits:** _(fill in at the review)_

## 1. Objective

Show the core promise of KinSync working end to end: the elder's phone learns what a normal day
looks like, the backend notices when an expected sign of activity does not arrive, and a family
member's phone gets an alert, **even if the elder's phone is switched off**. Vacation mode keeps a
planned change of routine from causing false alerts.

Review IV rubric (15 marks): progress towards 50% (3) · core functionality (3) · module
integration and interface coherence (3) · technical quality (2) · documentation, teamwork and
next-stage readiness (2) · individual contribution (2). See
[../idp/guidelines.md](../idp/guidelines.md#4-evaluation-rubrics).

## 2. Deliverables

| # | Priority | Deliverable | Repo | Reqs | Status |
|---|---|---|---|---|---|
| 1 | Must | **API contract and data model** for every Phase-3 endpoint, written before the code | docs | — | ✅ `023a2cc` |
| 2 | Must | **Nightly database backups** and a deployed, current `main` on the VM, before real tables exist | api, docs | — | ✅ `fc6100a` |
| 3 | Must | **Database schema** (Alembic), **device registration and bearer tokens** | api | NFR-4, FR-5.1 | ✅ `8548b3d` |
| 4 | Must | **Role selection and pairing**: elder shows a code, caregiver enters it; at most three caregivers | android, api | FR-1.1–FR-1.4 | ✅ API `8548b3d`; app screens `7a67fde`, paired on two real phones 2026-12-28 |
| 5 | Must | **Baseline engine**: rolling 14 days, ready after 7, recomputed nightly, on-device only | android | FR-3 | ✅ `fd0a3f7` |
| 6 | Must | **Deviation detector and nudge**: "Everything OK? Tap to confirm", 30-minute grace period | android | FR-4.1–FR-4.3 | 🟡 built in P6 |
| 7 | Must | **Heartbeat sync**: only a sign of activity and the next check-in deadline leave the phone | android, api | FR-7.2, NFR-1 | ✅ live since 2026-12-28 (P5) |
| 8 | Must | **Dead-man's switch and push**: scheduler finds missed deadlines, creates one alert, notifies all caregivers through FCM | api | FR-4.4, FR-4.5, FR-5.2, NFR-2 | 🟡 live since 2026-12-29 (P7); test with the elder's phone open |
| 9 | Must | **Minimal caregiver view**: receive the push, see open alerts, mark one resolved | android, api | FR-4.6, FR-6.3 | ✅ live since 2026-12-29 (P7) |
| 10 | Must | **Vacation mode**: start and end date, relaxed check, days left out of the baseline (Review III observation 3) | android | FR-4.7 (new) | 🟡 built in P8, on the demo phone since 2026-12-29; first real vacation open |
| 11 | Must | **Withdrawing consent** also unpairs and cancels the deadline, so it cannot cause an alert | android, api | FR-7.3 | 🟡 live since 2026-12-28 (P5); withdrawal tested on emulators only |
| 12 | Must | Consent text updated: what is now sent to the backend; everyone is asked again | android | FR-7.1 | ✅ `7a67fde` |
| 13 | Must | Tests for all of the above, and a recorded end-to-end escalation test | android, api | — | ⏳ |
| 14 | Nice | 30-day retention for raw events (Phase-2 N3) | android | NFR-1 | ⏳ |
| 15 | Nice | Battery measurement over 24 h (Phase-2 N4) | android, docs | NFR-3 | ✅ 24 h on the first elder's phone, 2026-12-30 and again with the last active time 2027-01-02: far below the 5 % goal (§7h) |
| 16 | Nice | Charging events (Phase-2 N1) | android | FR-2.8 | ✅ `78bdd3a`, on the demo phone since 2026-12-29 (§7h) |
| 17 | Nice | Call activity (Phase-2 N2) | android | FR-2.8 | ⏳ |
| 18 | Must | **Home screens**: app name and heart on both phones, "My family" opens first for the elder, clearer texts (added 2027-01-01) | android | NFR-6 | ✅ `2d7f599`, on both phones 2027-01-01 (§7j) |
| 19 | Must | **Last active time**, sent about every hour and shown to the family; the elder can switch it off (added 2027-01-01) | docs, api, android | FR-9 except FR-9.3, FR-9.5 | 🟡 api `de51084`, android `501a7aa`, `f90645e`; on both phones 2027-01-01; timing over a night seen 2027-01-02, one night with network open (§7i) |
| 20 | Must | **"Check now"**: a caregiver asks, the elder's phone answers by itself; the elder sees who asked (added 2027-01-01) | docs, api, android | FR-9.3, FR-9.5 | 🟡 api `de51084`, android `501a7aa`; real push works 2027-01-01, phone at rest open (§7i) |

**Must** = needed for the Review IV demo. **Nice** = only after every Must step works; whatever is
not reached moves to Phase-4. Phase-2 N5 (API draft) is now deliverable 1.

## 3. Out of scope

| Item | Where it goes |
|---|---|
| Care helper role: daily medicine / water / meals checklist (FR-8, Review III observation 2) | Phase-4; present the idea at Review IV |
| Neck strain and eye strain (Review III observation 1) | Not planned; discuss with the guide at Review IV, then decide |
| Full caregiver dashboard: status and trend (FR-6.1, FR-6.2) | Phase-4 |
| Automatic alert for an unusually long silence during the day; history or charts of active times | Phase-4 topic for the guide; no history is planned |
| Elder views and revokes single caregivers (FR-1.5) | Phase-4; withdrawing consent removes all of them in Phase-3 |
| General pause of collection (FR-2.6) | Phase-4 |
| SMS fallback (FR-5.3) | Later |

## 4. Implementation steps

Same workflow as Phase-2: implement → user reviews the diff → user tests on the phone → user
approves → commit and push → next step. Every change on the VM needs separate approval.

Target dates were accepted on 2026-12-25. They leave 24 Jan free before the review week.

| Step | Deliverable(s) | What gets built | How it is checked | Target | Status | Commit |
|---|---|---|---|---|---|---|
| P0 | 1 | Contract, data model, flows, acceptance criteria and an ADR for the deadline design in §5; check that the demo phone is still collecting | Team reviews the documents | 28 Dec | ✅ documents approved and demo phone checked 2026-12-25 (§7a) | docs `023a2cc` |
| P1 | 2 | Deploy current `main`, set up and test-restore backups, create the Firebase project | Runbook checks pass; a nightly backup file exists | 30 Dec | ✅ deploy, backup, test restore and Firebase project done 2026-12-25; nightly runs confirmed 2026-12-27 | api `fc6100a` |
| P2 | 3, 4 | API: Alembic schema, `/devices/register`, `/pair`, `/pair/redeem`, `/pairings`, token check | Tests; pairing with `curl` against a local server | 3 Jan | ✅ built, checked locally and deployed 2026-12-27 | api `8548b3d` |
| P3 | 5 | Android: baseline engine in plain Kotlin, nightly job, "your usual day" shown on the debug screen | Values match a separate count from the phone's database | 6 Jan | ✅ built 2026-12-27; matches on an emulator with a copy of the phone's data (§7b); installed on the demo phone the same day with the same result | android `fd0a3f7` |
| P4 | 4, 12 | Android: role selection, pairing screens, token storage, new consent text | Two phones pair; an existing Phase-2 install keeps its data and is asked for consent again | 10 Jan | ✅ built 2026-12-28; checked on emulators and on two real phones the same day (§7c) | android `7a67fde` |
| P5 | 7, 11 | API `/heartbeat` and unpairing; Android sync client with retry, consent withdrawal | Deadline on the server moves after phone use; none remains after withdrawal | 13 Jan | 🟡 built 2026-12-28; deployed and on both phones the same day (§7d); several days of watching open | api `f64dbc5`, android `613584e` |
| P6 | 6 | Android: deviation check, nudge notification, grace period | Shortened test window: nudge appears; a tap sends a heartbeat | 15 Jan | 🟡 built 2026-12-28; passes on emulators, installed on the demo phone the same day (§7e); first real question open | android `127872b` |
| P7 | 8, 9 | API scheduler, FCM, `/alerts`; Android caregiver push and alert list | Elder phone switched off → caregiver phone gets exactly one alert → resolved | 19 Jan | 🟡 built, deployed and installed 2026-12-29; real push received (§7f); test with the elder's phone switched off open | api `ae8bd0e`, android `0057dce` |
| P8 | 10 | Android vacation mode: dates, relaxed deadline, baseline exclusion, automatic end | A late first unlock raises no alert during vacation; 24 h of silence still does | 21 Jan | 🟡 built 2026-12-29; passes on emulators (§7g); on the demo phone since the same day, first real vacation open | android `640d8a4` |
| P9 | 13 | Full run-through, demo script, feature map for Review IV, trackers, tag `review-4` in both code repos | End-to-end test recorded with times | 19 Jan (was 23 Jan), after P14 | 🟡 material ready 2026-12-29, to be updated for P10 to P14; run-through and tag open | — |
| P10 | 19, 20 | Requirements FR-9, ADR-0008, API contract, data model, flows, privacy | Team reviews the documents | 3 Jan | ✅ approved 2027-01-01 | docs `9a784bb` |
| P11 | 19, 20 | API: `last_active` table, `PUT` and `DELETE /last-active`, check with silent push, new fields in `/pairings` | Tests, also against PostgreSQL; the apps on the phones keep working after the deploy | 6 Jan | ✅ built, tested and deployed 2027-01-01 (§7i) | api `de51084` |
| P12 | 18 | Android: header with app name and heart, "My family" first with the question on top, new texts on both phones | Screen tests; both phones | 12 Jan | 🟡 built 2027-01-01, passes on emulators (§7j); on the phones with P14 | android `2d7f599` |
| P13 | 19, 20 | Android: hourly update, answer to a check, switch, "checked at", caregiver cards with "Check now", consent version 5 | Tests, including one that an hourly update never delays an alert; update from the installed version keeps all data | 12 Jan | 🟡 built 2027-01-01, passes on emulators (§7i); on the phones with P14 | android `501a7aa`, `f90645e` |
| P14 | 15, 18–20 | Both phones: app closed for hours, offline, off, sharing off; new 24 h battery measurement | Checks in AC-9; battery below 5 % | 15 Jan | ⏳ | — |

**If time runs short:** drop the Nice items first, then reduce P7's caregiver view to the push and
one "resolve" button. Do not cut P1 (backups), P5's consent withdrawal or the tests. Within P11 to P13,
"Check now" moves to Phase-4 first; the hourly update stays.

### Where to resume (state on 2027-01-01)

**Next step: both phones (P14).** P10 to P13 are built, reviewed and pushed; the code to install is android
`f90645e` (normal build, version `0.3.0-phase3`). The VM runs api `de51084` since 2027-01-01 and needs no
change. The first elder's phone runs android `f90645e` since 2027-01-01 and has agreed to consent version 5. The
battery measurement is done (2027-01-02, §7h). Next: "Check now" at rest and with the phone switched off.

**Phones since 2027-01-01** (team decision):

| Phone | Before | Now |
|---|---|---|
| First elder's phone (Android 15) | Demo phone | Stays an elder's phone with all its data since September. The P14 checks and the battery measurement go on here |
| Second phone (Android 16) | Caregiver's phone | KinSync uninstalled and set up again as an **elder's phone**, carried every day by a team member. **Demo phone for Review IV** |
| Third phone | — | **Caregiver's phone for the demo**, connected to both elder's phones |

In notes dated up to 2027-01-01, "demo phone" means the first elder's phone and "caregiver's phone" the second phone.
Three entries (old or made by mistake) were deleted from the server on 2027-01-01, after a backup.

- [ ] Second and third phone: check that they run `f90645e`; older builds have no "Check now". The caregivers'
      phones should have it (team, 2027-01-02); the second phone is still to be confirmed
- [ ] Second phone: collects every day; "Your usual day" appears after 7 usable days (from about 2027-01-09)
- [ ] Second phone: screen lock, battery exemption and "Autostart" are set; a real push reaches it and the third phone

**P14, in this order:**

- [x] Back up the database of the elder's phone and verify the copy; keep the installed APK of both phones
- [x] Install on both phones with `adb -s <serial> install -r` (never uninstall, never clear the data)
- [x] Elder's phone: open KinSync and agree to the new text **at once**. KinSync pauses until then, and the
      deadline that the server holds goes on
- [x] Elder's phone: days, usual day, deadline and the connected family are still there; "My family" opens first
- [x] Caregiver's phone: the elder's card shows the last active time; "Check now" answers through a **real**
      silent push (only imitated on the emulators so far)
- [ ] "Check now" after KinSync on the elder's phone has been closed for hours, and in the morning after a night
      at rest. The timing of the hourly updates is known (§7i); the phone had no network in the night to 2027-01-02,
      so this is still to be tried (not urgent)
- [x] Elder's phone offline: "did not answer" after about 30 seconds, last known time stays
- [ ] The same with the elder's phone switched off (after the battery measurement, which it would spoil)
- [x] Sharing switched off while offline: the time disappears for the caregiver, the deadline stays
- [x] "Priya checked …" line on the elder's phone; a second check within 5 minutes is refused with the waiting time
- [x] New 24-hour battery measurement with this version (2027-01-02, §7h): 0.42 %, target below 5 %
- [ ] Record the results in §7i and §7j, the traceability matrix (FR-9, NFR-3) and the phone versions above

**After P14, to finish P9:** the demo script, the topics for the guide, the feature map (and its PDF), the draft of
review-4.md and the runbook were updated on 2027-01-01, and the second battery result was entered on 2027-01-02.
Still to do: the full run-through and the tags.

**Open questions to the team:** the answer on neck and eye strain (proposal: a break reminder only, no camera; to
be discussed with the guide); care helper role as Must for Phase-4; who did what in Phase-3; slides yes or no.

**Known limit:** the repeat of a consent withdrawal (`WithdrawalWorker`) can still get lost in the way described in
§7i, because no alarm runs after "Stop monitoring". Opening KinSync starts it again. Decide after Review IV.

**P9, review preparation:**

- [x] [Demo script](../idp/reviews/review-4-material/demo-script.md),
      [feature map](../idp/reviews/review-4-material/KinSync_Feature_Map.pdf),
      [topics for the guide](../idp/reviews/review-4-material/guide-topics.md) and a draft of
      [review-4.md](../idp/reviews/review-4.md) (2026-12-29)
- [x] Live API compared with the contract: the same 12 endpoints (2026-12-29), again with 15 on 2027-01-01
- [x] App version `0.3.0-phase3`
- [x] Battery result entered in §7h, the traceability matrix, the feature map and the demo script (2026-12-30)
- [ ] Full run-through on the second (elder) and third (caregiver) phone following the demo script, with times
- [ ] Tag `review-4` in both code repos, after the run-through has passed
- [ ] Slides, if the team wants a deck as at Review III

**Open checks, none of them blocks P9:**

- [ ] P7, both phones: switch the elder's phone off until after its real deadline (takes about a day). The
      caregiver's phone must get exactly one alert. Then switch it on and unlock it: the card must say that
      the elder is active again. Resolve it.
- [ ] P8, demo phone: turn on vacation mode for a day or two. No question at the usual time; the dates show
      on the main screen; it ends by itself; afterwards "Your usual day" is unchanged.
- [ ] Caregiver's phone: a push also arrives after KinSync has been closed for some hours (the first check
      can cover this).
- [ ] Demo phone: the deadline moves every day after the first unlock (watch for several days; it moved on 2026-12-30).
- [ ] Demo phone: one real "Everything OK?" question, with sound, answered with "I'm OK".
- [ ] Demo phone: a restart in the morning before the first unlock causes a heartbeat.
- [ ] Demo phone: KinSync restarts after Android closes it for lack of memory.
- [ ] Caregiver's phone: the elder is listed exactly once.
- [ ] VM: repeat the test restore now that tables exist
      ([runbook](../runbooks/postgres-backup-restore.md) § E).
- [ ] noip.com: confirm the hostname by 2027-01-23, just before the review
      ([runbook](../runbooks/dns-noip.md)).

**Installing on the demo phone:** unlock it first and tap "Install" at once; while it is locked, HyperOS
refuses with `INSTALL_FAILED_USER_RESTRICTED`. Verify the database backup before starting the install.

## 5. Design notes

Exact rules and numbers: [ADR-0007](../design/decisions/0007-phone-computed-check-in-deadline.md); for the last
active time [ADR-0008](../design/decisions/0008-share-last-active-time.md).

- **A heartbeat means a person was active, not that the phone is on.** It is sent after an unlock
  or a tap on the nudge. A background job must never send one by itself, otherwise a charging phone
  would hide an emergency.
- **The last active time is a separate message** (P11 to P13). It is sent every hour without a person, so
  it must never move the deadline, answer the question or change an alert.
- **The phone sends the next deadline.** Each heartbeat carries the time by which the next sign of
  activity is expected, in UTC. The backend only checks whether that time has passed without a newer
  heartbeat. This works when the phone is off, and it avoids time-zone rules on the server.
  The deadline is the end of the expected window plus the grace period plus a small allowance for
  delayed network delivery.
- **Vacation mode needs no vacation data on the backend.** During a vacation the phone sends a
  relaxed deadline (default: 24 h after the last activity, plus grace and allowance). The backend
  does not learn that the elder is away, which would be sensitive information. Starting vacation
  mode sends a new deadline at once; if the phone is offline, the app must say that the change has
  not reached the server yet.
- **Vacation and the baseline:** vacation days are marked and skipped, so the 14-day window uses the
  latest 14 normal days. The mode ends by itself on the end date and the earlier baseline applies
  again. An elder who forgets to switch it on is still protected by the nudge.
- **No baseline yet:** with fewer than 7 days of data no deadline is sent and no alert can happen.
  The app must show clearly that protection has not started.
- **One alert per missed deadline**, also after a restart of the service. The scheduler runs inside
  the API process, so the service must keep running with a single worker.
- **Offline phone:** a phone without network looks the same as an emergency to the backend. The alert
  text should say "no sign of activity received", not that something has happened.
- **Pairing codes** are short, so attempts must be rate-limited and codes must work once only.
  Tokens are stored as hashes on the backend.
- **Test settings** for short windows must exist only in debug builds and local configuration.

## 6. Suggested Review IV demo

1. Follow-up on the three Review III observations; agree on neck and eye strain, show the care
   helper idea.
2. "Your usual day" computed from the demo phone's own history.
3. Pair a second phone with a code.
4. Nudge appears after a (shortened) missed window; tapping it keeps everything normal.
5. Switch the elder's phone off → the caregiver's phone gets the alert → resolve it.
6. Turn on vacation mode and repeat a late start: no alert.
7. Show the backend tables: no raw activity stored.

## 7. Risks

| Risk | Effect | Action |
|---|---|---|
| Collection stops without anyone noticing, as on 7–13 Nov (§7a) | No heartbeat although the elder is well → false alert | Must be solved before P5: allow Autostart on Xiaomi, detect gaps, leave days with gaps out of the baseline |
| The demo phone runs short of memory: on 2026-12-28 Android closed the "Install via USB" prompt within a second, and KinSync while monitoring was off | Android may also close KinSync while it monitors → no heartbeat → false alert | In P5, check over several days that the foreground service stays alive or restarts |
| The first unlock after a phone restart happens before Android lets KinSync start, so it is not seen | A heartbeat is missing if the elder does not unlock the phone again before the deadline | Solved in P6: it counts if the phone has a PIN, pattern or password and is unlocked when KinSync starts. On the demo phone KinSync started a little over a minute after the PIN on 2026-12-28 (about three minutes on 2026-12-25); if the phone is locked again by then, the next unlock counts |
| A phone without any screen lock may never report "unlocked" (seen on an emulator) | KinSync never learns the usual day; no protection | Check on a real phone; say so during onboarding |
| Xiaomi "Autostart" blocks restarts (open since Phase-2) | Heartbeats stop after a reboot or after Android closes the app → false alert | Restart after a reboot worked on 2026-12-25 and, with Autostart allowed, on 2026-12-28; restart after Android closes the app is unproven (§7a). With Autostart allowed, the restart after an app update works (2026-12-28). Onboarding explains the setting (P5) |
| HyperOS may delay or hide the nudge | The elder is not asked before the family is told | Check on the demo phone: sound, lock screen, time of arrival |
| The usual day is forgotten because fewer than 7 usable days are left | No heartbeat can be sent, although an old deadline is still open → one false alert | Solved in P8: a learned usual day stays in use until a newer one can be calculated |
| Push delayed by battery saving | Late alert in the demo | High-priority FCM message; test on the real caregiver phone in P7 |
| Little time for a large scope | Must items unfinished | Follow the cut order in §4; review progress on 10 Jan |
| Firebase credentials leak (public repos) | Others can send pushes | Service-account JSON only on the VM, never in git |

## 7a. Demo-phone check (2026-12-25)

- KinSync `0.2.0-phase2` is running and collecting; the phone had been up for 60 days. The last 14
  full days all have unlocks, so the baseline engine (P3) has enough data at once.
- **Unlock gap, 7 to 13 November:** nothing was recorded for about six days. On 13 November Android
  closed the app several times because of low memory, and HyperOS last refused an automatic start
  that day. Most likely the app was closed and could not restart until someone opened it. The cause
  of the start of the gap is not proven.
- **"Last moved" stopped on 27 October**, one day after a reboot. The sensor is still registered but
  delivers nothing, similar to 2026-10-08. The baseline and the heartbeat do not use movement, so
  this does not block Phase-3, but the summary screen shows an old time. Another reboot on
  2026-12-25 did not bring it back (nothing recorded in the 25 minutes after KinSync started). To
  be investigated.
- **Update 2026-12-27:** "last moved" records again since 26 December, the day after the reboot, but
  far less often than before (9 times on 26 December, 62 on 26 October). Keep watching it.
- **Restart test, 2026-12-25:** after a reboot KinSync started by itself about three minutes later
  through `BootCompletedReceiver`, without being opened, and recorded unlocks and app use again.
  Shortly before that, HyperOS refused another automatic start (`TIMEZONE_CHANGED`: "process is not
  permitted to auto start").
- **Autostart setting:** Nithin reported it as turned on, but the phone still reports the matching
  permission as `ignore` (`appops get com.kinsync.android`, `MIUIOP(10008)`). Either the switch did
  not take effect or this value does not show it. Check the switch again.
- **Autostart is off (proven 2026-12-27):** after an in-place update HyperOS refused to start KinSync
  (`MY_PACKAGE_REPLACED`: "process is not permitted to auto start"), and it stayed off until the app
  was opened. So `MIUIOP(10008): ignore` does mean that the setting is off.
- **Autostart is on since 2026-12-27:** on 2026-12-28 the phone reports `MIUIOP(10008): allow`. A
  restart after Android closes the app is still to be proven in P5.
- **Restart after an app update works (2026-12-28):** with Autostart allowed, Android started KinSync
  about two seconds after the P5 update, and monitoring ran again without opening the app.
- The 03:00 start of the elder's day (ADR-0007) fits the data: unlocks between 00:00 and 03:00 are
  rare on this phone.

## 7b. Baseline check (P3, 2026-12-27)

A copy of the demo phone's database (version 4) was opened by the new version on an emulator. The
upgrade to version 5 kept all 16,401 unlock and screen events. The baseline was compared with a
separate count made with SQL and Python:

All values matched after rounding to whole minutes: usual first unlock, standard deviation (just
under 50 minutes), check-in window, unlocks a day and active hours, from the 14 usable days 13 to
26 December. The times themselves are not written here, because this repository is public and they
describe a real person's day.

- **Gap rule:** in the last 60 days, app use began in the same minute as the first unlock on every
  normal day. On 13 November it began many hours before KinSync recorded anything. That day is now
  left out by itself. This covers the "leave days with gaps out" part of the first risk in §7;
  a gap still means that no heartbeat is sent, so Autostart must be solved before P5.

- **On the demo phone:** updated in place from `0.2.0-phase2` after a database backup. The upgrade to
  version 5 kept all events, and the phone calculated the same values. Until `review-4`, going back to
  the old version needs that backup, because the old app cannot open a version 5 database.

## 7c. Role selection and pairing check (P4, 2026-12-28)

186 unit tests pass and lint is clean. All 83 instrumented tests pass on Android 10 and on
Android 15 emulators.

End-to-end run with two emulators (Android 10 as the elder, Android 9 as the caregiver) against a
local kinsync-api `8548b3d` with PostgreSQL 18 and TLS:

| Check | Result |
|---|---|
| Update of the demo phone's current build with Phase-2 consent | Recorded events kept; collection stops; consent asked again; no role question; collection runs after "I agree" |
| Elder shows a code, caregiver enters it | Both apps show the other person; the code disappears on the elder's phone |
| Wrong code, used code | "This code does not work" |
| Both apps restarted | Still connected |
| Elder's app in the background | No more requests |
| Backend stopped | Plain message; known names stay on screen |
| Profile deleted on the backend | Caregiver is asked for a name again |
| Stored data | Backend has role, names and the pairing only; token encrypted on the phone; no token or name in the device log |

**On real phones, 2026-12-28, against the live backend:** Nithin paired the demo phone (elder) with
the second phone (caregiver, Android 16). The demo phone was updated in place after a database backup
and kept all 16,564 unlock and screen events. After the new consent it collects again; collection had
paused for a few minutes. Both phones hold an encrypted registration. The caregiver's phone runs no
monitoring service and has no activity database.

"Stop monitoring" did not unpair yet at this point; P5 added it (§7d).

## 7d. Heartbeat and withdrawal check (P5, 2026-12-28)

API: quality gate passes; 107 tests pass on PostgreSQL 18. Android: 213 unit tests pass, lint reports
no errors, and all 93 instrumented tests pass on Android 9 and Android 10 emulators.

End-to-end run with two emulators against a local API with TLS; the elder's phone had ten made-up
past days with a first unlock around 07:06:

| Check | Result |
|---|---|
| Registered, not unlocked yet | Nothing sent |
| First unlock of the day | Deadline on the server: next day 08:51 = window end 08:06 + 45 min |
| More unlocks on the same day | No further heartbeat |
| Backend down during the unlock | The app says so; delivered by itself 58 s after the backend was back, screen off, same deadline |
| "Stop monitoring" with the backend down | Asks first; collection stops at once; the app says that the family is not disconnected yet |
| Backend back, app in the background and killed | Profile, pairing and deadline deleted after 59 s; the caregiver's list is empty |
| Device log | No name, no token, no crash |

**Bug found and fixed:** on Android 12 and older KinSync never saw an unlock, only the screen turning
on and off, because the unlock receiver was registered as "not exported". Such a phone would never have
learned a usual day. The two real phones have newer versions and were not affected.

**Live, 2026-12-28:** Nithin deployed the API (`f64dbc5`); `/health/db` is ok and `/heartbeat` refuses
a request without a token. The demo phone was updated in place after a verified database backup and
kept its data. After one real unlock its app shows the time of activity and the next deadline, and
nothing is waiting to be sent, so the live server accepted the heartbeat. The caregiver's phone was
updated too; it has no activity database and runs no monitoring service.

Open: see the deadline move on the live server over several days; check that KinSync keeps running on
the elder's phone. Withdrawal was not tried on the real phones, because it would delete their pairing.

## 7e. Nudge check (P6, 2026-12-28)

224 unit tests pass, lint reports no errors, and all 100 instrumented tests pass on Android 10 and
Android 15 emulators.

End-to-end run against a local API with a test build (window and grace period of one minute, so the
question is due after 60 s and the second one after 120 s):

| Check | Result |
|---|---|
| Usual window ends without an unlock | "Everything OK?" after 58 s |
| The same while Android 15 is in its deepest sleep | Also after 58 s |
| No answer during the grace period | "Are you OK?" after 118 s; it says that the family may get a message soon |
| No answer at all | No heartbeat, also after the deadline |
| Answer | Question disappears, "Thank you", heartbeat with a new deadline on the server |
| Phone locked with a PIN | The "I'm OK" button works without the PIN; a tap on the text does not. Unlocking always counts |
| Reboot with a PIN | Nothing before the first unlock; that unlock is then noted as activity |
| Device log | No name, no token, no crash |

Times in minutes for a demo: build with `-PKINSYNC_TEST_WINDOW_MINUTES=2`. The app then says "Test
version". Install the normal build again afterwards.

**Demo phone, 2026-12-28:** updated in place after a verified database backup. Android allows the exact
alarm because of the battery exemption. After a restart and one PIN entry KinSync started by itself
within about 75 seconds, without anyone opening it; the phone was still unlocked, so the unlock would
have counted. The registration was kept and the alarm was set again. No new heartbeat was due, because
that day had already been reported. The phone was connected by USB during the test.

Open: one real question on the demo phone, where HyperOS may delay or hide it; a restart in the morning
before the first unlock, to see the heartbeat it should cause.

## 7f. Alert check (P7, 2026-12-29)

### Backend

The quality gate passes. All 165 tests pass on PostgreSQL 18; three of them need row locks and are
skipped on SQLite.

End-to-end run on the development machine: the real service on PostgreSQL 18, a check every second
instead of every minute, a shorter start wait, and a local stand-in for FCM:

| Check | Result |
|---|---|
| Migration `0001` → `0002`, back and forward again | Works |
| Deadline passes during the wait after a service start | No alert until the wait is over |
| Deadline passed, two caregivers | One alert, one push each, with the content from the contract |
| Push token of an uninstalled app | Token deleted; the other caregiver still gets the push |
| Service restarted | No second alert, no second push |
| New heartbeat | Alert stays open and shows that activity resumed |
| One caregiver resolves | No longer in the other caregiver's open list; the name of the resolver is shown |
| Real Google server with a made-up key | Refused; logged as a failed attempt, the service keeps running |

Decided while building:

- A push that could not be delivered is dropped once the alert is resolved or the elder is active
  again. The alert stays visible in the app.
- Without a Firebase key the service starts and still creates alerts, but sends no pushes. It logs a
  warning at the start. A key file that is missing or broken stops the start.
- The scheduler catches every error and goes on after a minute, because a stopped scheduler would
  mean that no family is alerted any more.

### Caregiver app

240 unit tests pass, lint reports no errors, and all 109 instrumented tests pass on Android 10 and
Android 15 emulators.

End-to-end run on an Android 15 emulator with Google Play services, against the real service with a check
every second. The app got its push address from the real Firebase. The pushes themselves went through a
stand-in that handed them to the Firebase library in the app, because there is no service-account key yet:

| Check | Result |
|---|---|
| Caregiver registers | Push address is on the server within a second |
| Notifications not allowed | A red card explains why they are needed; "Allow" opens the Android question |
| Deadline passes, KinSync in the background | Notification 2 s after the deadline; a tap opens the alert |
| The same with the KinSync process ended | Also shown |
| The same with KinSync on screen | Notification, and the alert card within 15 s |
| The same push twice | One notification |
| Elder active again | Card changes to "Amma is active again" and stays until somebody resolves it |
| "Mark as resolved" | Asks "Is Amma OK?" first; then the notification is removed |
| Another caregiver resolves | Alert moves to "Earlier alerts" with that name within 15 s |
| Server not reachable | Alerts stay on screen with a warning; "No open alerts" is not shown; recovers by itself |
| Phone log | No name, no push address, no crash |
| Before a caregiver registers | No Firebase id is created and no push address is requested |

Decided while building:

- There is no separate detail screen. The caregiver screen shows every open alert in full at the top.
- Firebase starts only on a caregiver's phone. An elder's phone never asks for a push address.

### Live check, 2026-12-29

- Deployed after a manual backup: migration `0002` ran, Firebase key installed, `/health/db` ok.
- Caregiver's phone (Xiaomi, Android 16) updated in place after a copy of the old app was saved. It kept
  its registration, notifications were allowed, and it sent its push address by itself.
- A temporary test elder with a deadline 45 seconds ahead: the push arrived on the locked phone 57 seconds
  after the deadline, with sound. The alert was opened and resolved on the phone. The backend looks once
  a minute, so up to a minute is expected.
- The test elder was deleted afterwards, and with it the alert.

Open: the same with the elder's real phone switched off, and a push after KinSync has been closed for some
hours, because HyperOS may hold it back.

## 7g. Vacation mode check (P8, 2026-12-29)

277 unit tests pass, lint reports no errors, and all 123 instrumented tests pass on Android 10 and Android 15
emulators, among them the database update from version 5 to 6.

End-to-end runs against a local copy of the service with PostgreSQL. Both emulators first had the P7 app with
ten recorded days and were then updated in place.

Real times, Android 10 (usual window ends 08:06):

| Step | Deadline on the server | Result |
|---|---|---|
| Unlock on a normal day | Next day 08:51 | As in P5 |
| Turn on vacation mode at 13:31 | Next day 17:16 (27 h 45 min later) | Sent at once |
| Unlock 13 seconds later | Unchanged | Nothing sent; the phone remembers the activity |
| End it without a connection | Unchanged | The app says that the server does not know yet |
| Connection back | Next day 08:51 | Delivered within 2 s; the warning disappears |

Short test window of 1 minute, Android 15, phone left alone after vacation mode was turned on:

| Time after the tap | Result |
|---|---|
| 1 to 3 min | No question, although the usual window has ended |
| 3 min | "Everything OK?" |
| 4 min | "Are you OK?" |
| 5 min | One alert on the server |
| Next unlock | Question gone, new relaxed deadline, the alert notes that the elder is active again |

Decided while building:

- Two large buttons, "Earlier" and "Later", change each date. A calendar has small numbers that are hard to
  read and to hit.
- A vacation can be planned up to 30 days ahead. There is one current vacation at a time.
- Ending a vacation early makes today its last day (ADR-0007).
- The main screen offers vacation mode below the day's numbers, and shows it at the top while one is on or
  planned.
- With the short test window of N minutes, the relaxed limit is 3 × N minutes, so the review demo can show
  both cases.
- The consent text stays as it is: no new signal is collected and nothing new is sent.

Demo phone, 2026-12-29: updated in place after a verified backup. The database went from version 5 to 6 with
all records kept, the usual day is unchanged (14 usable days), and monitoring restarted by itself.

Open: a real vacation of a day or two on the demo phone.

## 7h. Charging events and battery measurement (deliverables 15 and 16)

**Charging events**, built 2026-12-29. KinSync stores the time when charging starts and stops, on the phone
only. They are listed under "My day" and "See everything KinSync recorded". They never cause a heartbeat,
because power can fail and come back without a person.

- The consent text names the new signal (version 4). After the update KinSync stands still until the elder
  agrees again. **Open the app and agree right after installing**, or an open deadline could cause a false
  alert.
- 279 unit tests and 132 instrumented tests pass on Android 10 and Android 15 emulators. On both, the P8 app
  was updated in place, asked for consent, and then recorded unplugging and plugging in.
- On the demo phone since 2026-12-29: all recorded rows kept, consent given again, and unplugging and
  plugging in the cable recorded.

**Battery measurement**, method. Android counts for every app how long it used the processor, sensors and wake
locks. The counters start again when the phone is unplugged at 100 %, so KinSync needs no code for this:

1. Install the final app and agree to the consent text.
2. Charge to 100 %, unplug, and use the phone as usual for 24 hours without charging it.
3. Connect it to the computer and read the statistics at once (`adb shell dumpsys batterystats`).

**First result**, without the last active time, demo phone, 2026-12-29 to 2026-12-30: 24 h 7 min without charging, on a day of heavy normal use.
The goal is less than 5 % a day (NFR-3).

| Measured | KinSync | Whole phone |
|---|---|---|
| Battery level | see the estimate below | 100 % to 5 %, about two thirds of it while the screen was on |
| Processor time | 1 min 7 s | 16 h 42 min, all cores added up; KinSync's share is 0.11 % |
| Kept the phone awake (wake locks) | 13 s | |
| Background jobs | 72 runs, 19 s in total | |
| Motion sensor | on all the time; it is a low-power sensor that other apps used as well | |
| Android's estimate of energy used | 5.8 mAh, 0.12 % of the learned capacity of 4934 mAh | |

- 5.2 of the 5.8 mAh are the screen during the 3 minutes in which KinSync was open. The background work
  is about 0.7 mAh.
- The monitoring service ran for the whole time. Android did not close it, and there was no crash.
- Android's estimates explain only about a third of the energy the phone really used. Even three times
  KinSync's estimate is below 0.5 %, so the goal is met with a wide margin.
- **Limits:** one phone, one day, and no comparison day without KinSync. Work that Google Play services and
  Android do for KinSync (activity recognition, app usage) is counted for them, not for KinSync. The
  measurement is to be repeated with the pilot users in Phase-4.
- HyperOS also shows a battery capacity of "4.00 mAh" and wrong totals based on it. The numbers above do not
  use them.

**Second result**, with the last active time (android `f90645e`), same phone and method, 2027-01-01 to
2027-01-02: 24 h 14 min without charging.

| Measured | First result | With the last active time |
|---|---|---|
| Battery level of the phone | 100 % to 5 % | 100 % to 24 % |
| KinSync open on the screen | 3 min | 15 min |
| Processor time of KinSync | 1 min 7 s, 0.11 % of the whole phone | 2 min 9 s, 0.24 % of the whole phone |
| Kept the phone awake (wake locks) | 13 s | 14 s |
| Background jobs | 72 runs, 19 s in total | 105 runs, 37 s in total |
| Android's estimate of energy used | 5.8 mAh, 0.12 % of 4934 mAh | 21.0 mAh, 0.42 % of 4960 mAh |
| Of that, without the screen | about 0.7 mAh | about 0.8 mAh |

- The estimate is higher because KinSync was open five times as long. The work in the background, which now
  includes the hourly update, costs almost the same as before.
- The goal of less than 5 % is met again with a wide margin. The monitoring service ran the whole time, with no crash.
- The phone had no network from 01:17 to 06:44, so about five hourly updates are missing from this result. The
  limits named above apply here too.

## 7i. Last active time (deliverables 19 and 20)

**Server part (P11)**, built 2027-01-01. Three new calls, one new table and one new column, as in the
[API contract](../design/api-contract.md).

- 184 tests pass on SQLite; on PostgreSQL 18 all 188 pass, among them ten checks at the same moment that
  send exactly one push. The quality gate passes.
- One test checks that a report changes neither the deadline nor an open alert (FR-9.6).
- The migration was tried on a PostgreSQL database with a pairing and a deadline in it: both are kept, also when
  going back to the version before.
- The apps now on the phones ignore the new fields in `/pairings`, so they need no update for the deploy.
- Deployed on 2027-01-01 with migration `0003`. Checked from outside: `/health` and `/health/db` answer `ok`, all
  15 endpoints are there, and the new ones answer `401` without a token.

**App part (P13)**, built 2027-01-01, on both phones since the same day.

- The elder's phone sends the last active time about every hour and answers "Check now" by itself. "My family"
  has the switch and shows, for example, "Priya checked today at 14:10".
- The caregiver sees when each person was last active, when the phone last reported, and "Check now". After 3
  hours without a report a line says that the phone may be off, at rest or without internet.
- 300 unit tests pass, and 153 screen and database tests on Android 10 and on Android 15. One test sends 30
  hours of updates: the deadline stays the same and no heartbeat is sent (FR-9.6).
- Tried on two emulators with a local server, updating a paired elder app from P12:
  - Nothing was sent before the elder agreed to the new text. The pairing was kept.
  - The time was exactly when the screen was switched off. A screen that lit up by itself did not change it.
  - The phone answered "Check now" also after its app process had been ended.
  - Offline, the caregiver read "did not answer" after 31 seconds and still saw the last known time.
  - Switched off while offline, the time was deleted 2 seconds after the phone was online again.
  - "Stop monitoring" deleted everything and ended the hourly updates.
- **Found while testing:** a periodic WorkManager job can lose its next run if another job is added at the
  moment it finishes, and then stays away until Android starts KinSync again. All three regular jobs (app usage,
  usual day, last active time) are therefore started by alarms now. The repeat of an undelivered heartbeat had the
  same weakness, which could have caused a false alert; each alarm now starts it again.
  - Tried on both emulators with an update from the version on the elder's phone (`78bdd3a`): the old periodic
    jobs are gone, the nightly job ran by itself after 03:30, and the app-usage job ran again by itself.

**On the real phones (P14)**, 2027-01-01, both updated in place to `f90645e`:

- No recorded row was lost, the usual day and the deadline are the same as before, and the family is still
  connected. The two old periodic jobs are cancelled and the three new alarms are set. No crash on either phone.
- "Check now" through a real silent push from Google: the new time was on the caregiver's phone after about 4
  seconds, with KinSync in the background on the elder's phone.
- A second check 45 seconds later was refused with the waiting time. The elder's phone showed who had checked.
- Elder's phone offline: "did not answer" after about 32 seconds (read from the screen every few seconds), and the
  last known time stayed.
- Sharing switched off while offline: once the phone was online again, the caregiver read "No last active time is
  shared". The deadline stayed. Switched on again, the time came back.
- **Hourly updates over a day and a night**, read from the phone's own statistics on 2027-01-02:
  - The phone started the update 19 times in about 24 hours, so a little less than once an hour. Most
    updates came 53 to 70 minutes after the one before. Some gaps were up to about 2 hours long.
  - From 01:17 to 06:44 Wi-Fi and mobile data were off while the phone was at rest, and nothing could be sent.
    KinSync reported about 3 seconds after the phone was unlocked and online again. What switched the network
    off is not known, probably battery saving. The team accepts this (2027-01-02): a phone may sleep at night.
  - For the family this means that the card can say in such a night that the phone may be off or without
    internet, and "Check now" gets no answer. The check-in deadline is not affected.
  - The nightly calculation of the usual day ran at 03:59, within its window, without network.
- **Still open:** a check after KinSync has been closed for hours and after a night at rest with network, and the
  elder's phone switched off.

## 7j. New home screens (deliverable 18)

**P12**, built 2027-01-01, on both phones since the same day.

- The elder's app opens on "My family". From there, buttons lead to "Your day so far", "My day, hour by hour",
  "Vacation mode" and "See everything KinSync recorded". "Your day so far" no longer has these buttons.
- "Everything OK?" is at the top of "My family", also when the page was scrolled down. It stays on "Your day so
  far" too. A vacation that is on or planned comes next.
- The main pages of both phones start with the green heart and "KinSync".
- New texts: "Here for you" above the family's names, "Connect someone in your family" when there is nobody, and
  "People you care for" on the caregiver's phone, with one card for each person. "My day" explains what it lists.
- "My family" now asks the server for the list every 30 seconds instead of 5, because it is the main page. While a
  code is shown it still asks every 5 seconds.
- 280 unit tests pass, and 138 screen and database tests on Android 10 and on Android 15.
- Tried on two emulators with a local server: pairing through the new screens, and a real question after
  a one-minute test window, answered with "I'm OK" on "My family". Dark mode and large text were looked at too.

## 8. Decisions (2026-12-25)

1. Owners and target dates in this plan are accepted.
2. Caregiver phone for tests and the demo: Nithin's second Android phone. Changed on 2027-01-01: that phone is now
   the elder's phone for the demo, and a third phone is the caregiver's (§4, "Where to resume").
3. Nithin creates and owns the Firebase project. Done 2026-12-25: Android app `com.kinsync.android`
   registered; `google-services.json` is in the local kinsync-android `app/` folder and ignored by
   git. The service-account key is created only in P7.
4. A vacation can last a few days, set by its start and end date. The relaxed limit within a
   vacation stays at the default of 24 h without activity.

## 9. Definition of Done

- [ ] All Must deliverables done and tested on two real phones
- [ ] Escalation shown with the elder's phone switched off
- [x] Backups running and one restore tested before the first migration on the VM (2026-12-25)
- [x] Each Review III observation has a recorded response in [review-3.md](../idp/reviews/review-3.md)
- [x] API contract agrees with the live OpenAPI schema (12 endpoints on 2026-12-29, 15 on 2027-01-01)
- [ ] [traceability.md](../specs/traceability.md) and [roadmap.md](roadmap.md) updated with SHAs
- [ ] Last active time meets AC-9 on both real phones, and the battery is measured again with it
- [ ] Both code repos tagged `review-4` at the demoed commits

## 10. Deviations from plan

| Planned | Now | Why |
|---|---|---|
| Days with gaps handled before P5 | Left out of the baseline already in P3 | The demo phone's app usage shows such days reliably |
| Token in `EncryptedSharedPreferences` or the Android Keystore | Android Keystore directly | Google has deprecated `EncryptedSharedPreferences` |
| `GET /pairings` not assigned to a step | Built in P2 | The pairing screens in P4 need it |
| No activity time leaves the phone; the family hears only from alerts | The last active time is shared about hourly and on request (FR-9, ADR-0008) | Team decision 2027-01-01: families want to see that all is well, not only that something is wrong |
| Travel mode in Phase-4 as part of pausing collection (FR-2.6) | Vacation mode in Phase-3 as its own requirement (FR-4.7); collection continues | Review III observation 3; it belongs with the baseline and the missed-heartbeat check |

## 11. Commit log

### kinsync-docs
| SHA | Date | Summary |
|---|---|---|
| `94d3d00` | 2026-12-25 | Review III feedback recorded |
| `381b6c0` | 2026-12-25 | Phase-3 plan; FR-4.7 and FR-8 added |
| `023a2cc` | 2026-12-25 | P0: API contract, schema, flows, ADR-0007 |
| `eb29e71` | 2026-12-25 | P1: backup runbook fixes |
| `3f13df1` | 2026-12-25 | P1: VM commands without a login shell, deploy and demo-phone check recorded |
| `58722d0` | 2026-12-25 | P1: backup setup recorded |
| `5d5df7e` | 2026-12-25 | P1: Firebase setup, phone checks and resume notes |
| `2740803` | 2026-12-27 | Common principles v2.0.0: co-author rule |
| `3ee249a` | 2026-12-27 | P2 recorded; P1 closed |
| `676e592` | 2026-12-27 | P2 deploy recorded |
| `7387daf` | 2026-12-27 | P3 recorded |
| `2bc7390` | 2026-12-28 | P4 recorded |
| `53109c5` | 2026-12-28 | P5 recorded |
| `5f9899e` | 2026-12-28 | P5 deploy and first live heartbeat |
| `0af89c1` | 2026-12-28 | P6 recorded |
| `ade07bd` | 2026-12-28 | P6 on the demo phone, reboot test |
| `8be49d6` | 2026-12-28 | Roadmap and resume notes for P7 to P9 |
| `81e0730` | 2026-12-29 | P7 backend recorded |
| `3e1be1d` | 2026-12-29 | P7 caregiver app recorded |
| `2a3582b` | 2026-12-29 | P7 deploy and first real push recorded |
| `57890a5` | 2026-12-29 | P8 recorded |
| `e74925b` | 2026-12-29 | P8 on the demo phone |
| `3e9e891` | 2026-12-29 | Charging events and battery method recorded |
| `58bfb6e` | 2026-12-29 | Charging events on the demo phone |
| `9d80998` | 2026-12-29 | P9: demo script, feature map, topics for the guide |
| `9504bd7` | 2026-12-30 | 24-hour battery measurement recorded |
| `9a784bb` | 2027-01-01 | P10: last active time and home screens specified |
| `b0c3fd2` | 2027-01-01 | P11: server part recorded |
| `42846b7` | 2027-01-01 | P11 deploy and P12 recorded |
| `dccbbbb` | 2027-01-01 | P13 recorded |
| `72898f3` | 2027-01-01 | Alarm-based jobs and steps for P14 recorded |
| `6218daa` | 2027-01-01 | First P14 tests on both phones |
| `61716ff` | 2027-01-01 | Review IV material updated for the last active time |
| `c6c8901` | 2027-01-01 | New phone roles for Review IV |

### kinsync-api
| SHA | Date | Summary |
|---|---|---|
| `9e2c0dc` | 2026-12-25 | P1: ignore Firebase service-account keys (deployed to the VM) |
| `fc6100a` | 2026-12-25 | P1: `backup.sh` runs from any directory (deployed 2026-12-27) |
| `8548b3d` | 2026-12-27 | P2: schema, registration, tokens, pairing; `/health/db` answers 503 when PostgreSQL is down (deployed 2026-12-27) |
| `f64dbc5` | 2026-12-28 | P5: heartbeat and consent withdrawal (deployed 2026-12-28) |
| `ae8bd0e` | 2026-12-29 | P7: alert scheduler, push and alert endpoints (deployed 2026-12-29) |
| `bbe2718` | 2026-12-29 | Documentation only: what comes after P7 |
| `de51084` | 2027-01-01 | P11: last active time, "Check now", migration 0003 (deployed 2027-01-01) |

### kinsync-android
| SHA | Date | Summary |
|---|---|---|
| `ddda215` | 2026-12-25 | P1: ignore the Firebase client config file |
| `b722679` | 2026-12-27 | Co-author rule for commits |
| `fd0a3f7` | 2026-12-27 | P3: baseline engine, database version 5 |
| `7a67fde` | 2026-12-28 | P4: role selection, pairing screens, encrypted token, consent version 3 |
| `613584e` | 2026-12-28 | P5: heartbeat with retry, withdrawal, unlock fix for Android 12 and older |
| `127872b` | 2026-12-28 | P6: nudge, grace period, first unlock after a reboot |
| `0057dce` | 2026-12-29 | P7: caregiver alerts and pushes (on the caregiver's phone since 2026-12-29) |
| `640d8a4` | 2026-12-29 | P8: vacation mode, database version 6 (on the demo phone since 2026-12-29) |
| `78bdd3a` | 2026-12-29 | Charging events, consent version 4, database version 7 |
| `ce3fda3` | 2026-12-29 | Version `0.3.0-phase3` |
| `2d7f599` | 2027-01-01 | P12: "My family" first, app name and heart, new texts |
| `501a7aa` | 2027-01-01 | P13: last active time, "Check now", consent version 5 |
| `f90645e` | 2027-01-01 | P13: regular jobs started by alarms, pending heartbeat repeated |
