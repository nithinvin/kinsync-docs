# ADR-0007: The phone sends its next check-in deadline

- **Status:** Accepted; extended by [ADR-0008](0008-share-last-active-time.md) (2027-01-01), which shares the last active time in a separate message. All rules below still apply
- **Date:** 2026-12-25
- **Deciders:** KinSync team

## Context
The backend must notice a missing sign of activity even when the elder's phone is off (FR-4.4,
NFR-2). The first design sent a daily expected window (`expected_window_start` / `_end`) and let
the backend compare it with the last heartbeat. That needs the elder's time zone, and vacation
mode (FR-4.7) would have to be known to the backend as well. Vacation dates are sensitive: they
say when a home is empty.

## Decision
Each heartbeat carries **one UTC time: the deadline for the next sign of activity**. The backend
only checks whether that time has passed. All rules about what is normal stay on the phone.

**What counts as activity:** a phone unlock, or a tap by the elder on the nudge or on the vacation
settings. Background work, charging and movement never cause a heartbeat.

Added 2026-12-28 (P6): the first unlock after a reboot is not visible to the app, because Android starts
apps only afterwards. It counts if the phone has a PIN, pattern or password and is unlocked when KinSync
starts. A phone without one, or one that restarted by itself and is still locked, sends nothing.

**The elder's day** runs from 03:00 to 03:00 local time, so using the phone after midnight does not
count as getting up.

**Usual check-in window** = median first unlock ± the larger of 60 minutes and twice the standard
deviation, from the latest 14 usable days in the last 30. Vacation days, days without data and
days with a recording gap in the morning (apps used more than 5 minutes before KinSync recorded
anything; added 2026-12-27 in P3) are not usable. At least 7 usable days are needed; before that no
heartbeat is sent.

Added 2026-12-29 (P8): a usual day that was learned once stays in use until a newer one can be calculated.
Otherwise two vacations in a row would leave fewer than 7 usable days and end the protection unnoticed.

**Deadline**, decided by the kind of day that comes *next*:

| Next day | Deadline | Heartbeat sent |
|---|---|---|
| Normal | End of tomorrow's window + 30 min grace + 15 min allowance | First activity of the day |
| Vacation | Last activity + 24 h + 3 h + 30 min grace + 15 min allowance | First activity of the day, then on activity at most every 3 h |

In a vacation the nudge appears after 24 h without activity. The extra 3 h covers
activity that was not reported because of the 3-hour limit; the phone remembers the latest such activity,
so the 24 h count from the last real activity. A vacation lasts at most 14 days, so 14 normal days still fit into the 30-day look-back.
Turning vacation mode on, changing it or ending it is a tap by the elder, so it always sends a
heartbeat at once. Ending it early makes today its last day (added 2026-12-29, P8): today was not a usual day,
so it stays out of the baseline, and the usual window applies again from tomorrow.

**Example, normal day:** median first unlock 07:00, standard deviation 20 min → window ends 08:00.
Nudge at 08:00, grace ends 08:30, backend deadline 08:45.

**Example, vacation:** heartbeat at 10:00 on Monday → deadline 13:45 on Tuesday. Caregivers are
alerted between 24 h 45 min and 27 h 45 min after the last activity.

## Alternatives considered
- **Backend compares windows:** needs time zones and vacation dates on the backend.
- **Regular "phone is alive" signal:** would keep reporting while the elder lies unconscious next to
  a charging phone.
- **Heartbeat on every unlock:** shows the backend how often the phone is used (against NFR-1).

## Consequences
- The backend check is one simple query and does not depend on the phone being reachable.
- Only the latest deadline is stored, so the backend holds no history of when the elder gets up.
- The backend cannot tell a missing person from a missing network. The alert text must say
  "no sign of activity received".
- **Known limit:** if something happens after the first unlock of a normal day, the alert comes only
  after the next morning's deadline, which can be about a day later. A check for unusually long
  silence during the day is a candidate for Phase-4 tuning.
- An elder who changes time zone without vacation mode may be nudged at the wrong local time until
  the next activity.
- The numbers above are defaults to be tuned with pilot data in Phase-4.
