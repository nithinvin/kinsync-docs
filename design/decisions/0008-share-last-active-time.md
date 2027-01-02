# ADR-0008: Share the time the elder was last active

- **Status:** Accepted
- **Date:** 2027-01-01
- **Deciders:** KinSync team

## Context
Until now caregivers hear from KinSync only when something may be wrong. The elder's phone sends one
heartbeat a day, and it says when the next sign of activity is expected, not when the last one was
([ADR-0007](0007-phone-computed-check-in-deadline.md)). Families want to look at any time and see when the
person was last active. It also eases the known limit of ADR-0007: after the first unlock of a day nobody
notices a long silence until the next morning.

The requirements so far promised that no activity time leaves the phone (FR-7.2, NFR-1). Sharing one is a
deliberate change of that promise, so it needs clear limits and the elder's consent.

## Decision
The elder's phone shares **one time: when the phone was last used**. Nothing else about the day is sent.

| Question | Rule |
|---|---|
| What counts? | Phone use only: the end of the last period in which the phone was unlocked and in use, or the present moment while it is in use. Movement, walking, charging and a screen that lights up by itself do not count |
| When is it sent? | About once an hour, and when a caregiver asks with "Check now". Android may delay the hourly update, mostly at night |
| Is it sent without new activity? | Yes, with the same time as before. The server notes when the phone reported, so the family can tell a quiet person from a phone that is off or offline |
| How does "Check now" reach the phone? | The server sends a silent push; the phone answers with the time. The elder does nothing and hears nothing |
| How often can a caregiver ask? | Once every 5 minutes per elder, counted for all caregivers together |
| What does the server keep? | The newest time and when it was reported. Each update replaces the last one |
| What can the elder do? | Switch sharing off on "My family"; the server then deletes the time. The elder also sees who checked last, and when |
| Who sees it? | Only caregivers linked to the elder |

**It never touches the alerts.** This message is separate from the heartbeat. It does not move the
check-in deadline, does not answer "Everything OK?" and does not mark an open alert as "active again". A
phone that lies on a table and reports every hour must not hide an emergency.

It works from the day the family is connected and does not need a learned usual day. In vacation mode it
goes on unchanged; the elder can switch it off.

The consent text names the time, how often it is sent and who sees it (version 5). Nothing is shared
before the elder has agreed to it. After that, sharing is on until the elder switches it off.

## Alternatives considered
- **Put the time into the heartbeat:** one message less, but every hourly update would then also carry a
  deadline. One mistake there could postpone an alert.
- **Only "Check now", no hourly update:** if the phone is off, the family would see nothing at all or a very
  old time.
- **Only the hourly update:** simpler and without a push to the elder's phone. It stays as the fallback if
  "Check now" is not ready in time for Review IV.
- **Also count movement or walking:** someone else may pick up or carry the phone, and the family would be
  reassured wrongly.
- **Rough times such as "this morning":** more private, but it does not answer the question the family asks.
- **Ask the elder before each answer:** this is an active check-in, which KinSync wants to avoid.

## Consequences
- **Less privacy than before.** A caregiver who looks often can work out when the elder sleeps or is busy.
  The switch and the line "checked at" let the elder notice and stop this. The server could observe the same,
  because it receives the updates; it stores only the newest one.
- Nightly database backups keep the time of that night for 14 days, also after the elder has switched
  sharing off.
- An elder who rarely uses the phone looks inactive for hours. The app must call it phone use, show when the
  phone last reported, and not present a long pause as an emergency.
- "Phone did not answer" has many harmless causes: no network, phone off, or Android holding the push back.
  The app shows the last known time next to it.
- The elder's phone now needs a push address as well. The silent push carries no name and no time.
- More messages use more battery. The measurement of 2026-12-30 (0.12 %) does not cover this. Repeated on
  2027-01-02 with the hourly update: the background work costs about the same ([phase-3 §7h](../../plan/phase-3.md)).
- The server could later raise an alert after an unusually long silence during the day. That is not part of
  this decision; it stays a topic for Phase-4.
