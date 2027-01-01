# Review IV demo script

**Review:** IV, 25–29 Jan 2027 (15 marks), guide.
**Phase:** [phase-3](../../../plan/phase-3.md).
**App version:** kinsync-android `0.3.0-phase3`, tag `review-4`.
**Length:** about 19 minutes, then the [topics for the guide](guide-topics.md).

Two phones: **E** is the elder's phone (the demo phone, carried every day by a team member, real data since
2027-01-01), **C** is the caregiver's phone. Never uninstall KinSync on E or clear its data.

C is also connected to a second elder's phone, which has data since September. C therefore shows
two cards: always use the card of E. An alert on the other card during the demo would be a real one.

## Times to know

The demo uses the "Test version", in which minutes replace hours. The clock starts at the **last** unlock of
E or tap on "I'm OK". Every new unlock starts it again.

| What happens if E is left alone | Test version | Normal version |
|---|---|---|
| "Everything OK?" | after 2 min | end of the usual window the next day |
| "Are you OK?" | after 4 min | 30 min later |
| C gets the alert | after 5 to 6 min | 15 to 16 min later |
| With vacation mode: "Everything OK?" | after 6 min | after 24 h without activity |
| With vacation mode: C gets the alert | after 9 to 10 min | 24 h 45 min to 27 h 46 min after the last activity |

## The day before

1. Follow the [demo-phone runbook](../../../runbooks/android-demo-device.md): backend check, database backup.
2. Build both versions from the tag `review-4` and keep both files on the laptop:
   ```bash
   ./gradlew assembleDebug -PKINSYNC_TEST_WINDOW_MINUTES=2
   cp app/build/outputs/apk/debug/app-debug.apk ~/kinsync-review-4-test.apk
   ./gradlew assembleDebug
   cp app/build/outputs/apk/debug/app-debug.apk ~/kinsync-review-4-normal.apk
   ```
3. Do **not** leave the test version on E overnight: it would alert C every time E rests for five minutes.
4. Charge both phones. Check that E has a screen lock and vacation mode is off.
5. Open the [feature map PDF](KinSync_Feature_Map.pdf) on the laptop. Keep a screen recording of a complete
   run-through in case a phone or the network fails.

## 30 minutes before

1. Unlock E and install the test version; tap "Install" on the phone at once:
   ```bash
   adb -s <elder-serial> install -r ~/kinsync-review-4-test.apk
   ```
2. Open KinSync on E. It opens on "My family", which must say that this is a test version and show the
   caregiver. "Show my family when I was last active" must be on.
3. Open KinSync on C. The card with the elder's name must show "Last active today at …". Do **not** tap "Check
   now" in the last 5 minutes before the demo: a second check within 5 minutes is refused.
4. Connect both phones to a network that works, better a hotspot than the venue Wi-Fi. Turn the sound on.
5. Close alerts on C that came from the preparation.

## On the day

| # | Time | Show | Say |
|---|---|---|---|
| 1 | 2 min | Laptop: feature map, answers to Review III and the Phase 3 lane | Vacation mode, asked for at Review III, is built. New since then: the family can see when the phone was last used. The care helper role is planned for Phase 4 in a small version. We would like to discuss neck and eye strain at the end. |
| 2 | 1 min | E: "My family" opens first. Tap "See everything KinSync recorded", show "Your usual day", go back | KinSync worked this out from this phone's own last 14 usable days. The calculation runs on the phone, every night. |
| 3 | 1 min | E: "My family" → "Get a code". C: type it in and tap "Connect" | A code with six digits, valid for ten minutes, works once. At most three people. (C is connected already, so the list does not change.) |
| 4 | 2 min | C: "Last active" on the elder's card, then tap "Check now". After a few seconds the new time appears. E: "… checked today at …" and the switch below it | The family can see that all is well, not only that something is wrong. The elder's phone answers by itself. The elder sees who asked and can switch it off. The family sees only when, never what. |
| 5 | 2 min | Lock E and put it on the table. Laptop: architecture diagram | For the alert, the phone tells the server by when it expects the next sign of activity. The server only checks whether that time has passed. The last active time is separate and can never hold back an alert. |
| 6 | 1 min | E asks "Everything OK?" by itself. Tap "I'm OK" | The elder is asked before anyone is alarmed. The tap counts as a sign of activity. |
| 7 | 1 min | **Switch E off**, right after the tap | Now the phone cannot send anything. This is the case that matters: battery empty, phone broken, or worse. |
| 8 | 4 min | Laptop: privacy, server tables, test results (below). When 5 minutes have passed since step 4, tap "Check now" on C again: after about 30 seconds it says that the phone did not answer | See below. The last known time stays on the screen. The alert arrives five to six minutes after the tap in step 6. |
| 9 | 1 min | C: the push arrives. Open it | It says who and when, and to call or visit. It names no app, place or habit. |
| 10 | 1 min | Switch E on and enter the PIN. Meanwhile resolve on C: "Mark as resolved" | Every connected family member sees who resolved it. If E has reported by then, C shows "is active again". Do not wait for it. |
| 11 | 3 min | E: "My family" → "Vacation mode" → "Turn on vacation mode". Leave E alone for a little over 2 minutes | On a normal day the question would have come after 2 minutes. Nothing happens. It comes later, so a real problem on a vacation is still noticed. End the vacation afterwards. |

**For step 8**

- What leaves the phone: the name typed in, the time of the last sign of activity, the next expected time and,
  unless the elder switches it off, when the phone was last used. Also an address through which Google can
  reach the phone. No app names, no movement, no places.
- Server tables, from the [data model](../../../design/data-model.md): none can hold app names, movement or a
  history of activity. Only the newest last active time is kept; each new one replaces the one before.
- Test results: 300 logic tests and 153 screen and database tests for the app, 188 tests for the backend. All pass.
- The live API description at `https://kinsync.ddns.net/docs` has the same 15 endpoints as the
  [contract](../../../design/api-contract.md), which was written first.

**If time is short:** leave out step 3 first, then step 11, then the second check in step 8.

## Right after the review

The test version must not stay on E.

1. Unlock E and install the normal version:
   ```bash
   adb -s <elder-serial> install -r ~/kinsync-review-4-normal.apk
   ```
2. Open KinSync, end the vacation if one is still on, then lock and unlock E once.
3. Check that "My family" no longer mentions a test version. Close open alerts on C.

## Likely questions

- **Why not send the activity to the server and decide there?** Then the server would hold a diary of the
  elder's life. Now it holds only the newest times: the last sign of activity, the next expected one and when
  the phone was last used.
- **Is the last active time not surveillance?** It can feel like that, so the elder decides. The consent text names
  it, one switch stops it and deletes it on the server, and the elder sees who asked and when. It is one time,
  without a history. The reasons are in [ADR-0008](../../../design/decisions/0008-share-last-active-time.md).
- **Why does the time on C sometimes look old?** The phone reports about once an hour, and Android may delay that
  while the phone is at rest. After 3 hours without a report C says so. "Check now" asks at once.
- **If the phone reports every hour, can a fallen person go unnoticed?** No. The reports never move the deadline.
  Only the elder using the phone or tapping "I'm OK" does.
- **What if only the internet is down?** The server cannot know the difference. The alert therefore says that
  the phone may be off or offline, and asks the family to call or visit.
- **How long until the family is told?** With a usual window that ends at 08:00: question at 08:00, alert at
  08:45. If something happens after the first unlock of a day, it can take until the next morning. This is a
  known limit and one of the topics for the guide.
- **Does charging the phone count as a sign of life?** No. Power can come back without a person.
- **What if the elder forgets vacation mode?** KinSync asks "Everything OK?" first.
- **Battery?** We measured 24 hours on the elder's phone that has data since September. KinSync used about 1 minute of processor time, 0.1 % of
  the phone's total. Android estimates 0.12 % of the battery; our goal is below 5 %. That was before the last
  active time was added. _(Replace with the result of the second measurement, 2027-01-01 to 02.)_ It is one
  phone and one day, and work that Google Play services does for KinSync is not included, so we will repeat it with the
  pilot users ([phase-3 §7h](../../../plan/phase-3.md)).
- **Who did what?** Android app: Sri Hasini Chowdhary G. Backend, server and documents: Nithin
  Vinayagamoorthy. _(Team to confirm for Phase 3.)_

## If something goes wrong

| Problem | Do |
|---|---|
| No question after 2 minutes | Was E unlocked again? The clock starts again. Otherwise open KinSync once and check "My family". |
| No alert on C after 7 minutes | Open KinSync on C: the alert is on the main screen even if the push is late. |
| "Check now" says that the phone was asked a short time ago | Go on and come back to it: one check in 5 minutes is the limit. |
| "Check now" gets no answer although E is on | E needs internet and Google Play services. Open KinSync on E: the time is sent when the app opens. |
| Venue network blocks the server | Use a phone hotspot. |
| Install refused with `INSTALL_FAILED_USER_RESTRICTED` | Unlock E and try again; tap "Install" at once. |
| A phone fails | Show the recording and go on with the feature map. |
