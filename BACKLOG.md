<!-- Generated from the development repository's backlog. Edits made here are overwritten. -->

# Backlog

The work that remains before the Air Assault rebuild can ship, and what is parked for later. This page is
regenerated with every development update; the technical notes behind each item stay in the development
repository.

**Needs** shows what an item waits on: the Apple developer account, a physical device, a decision, or only
code. **Status** is Open, Blocked (by another item) or Parked.

## Release blockers

What stands between the rebuild and a TestFlight build.

| ID | Item | Needs | Status |
|---|---|---|---|
| B1 | Game Center setup in App Store Connect | Apple developer account | Open |
| B2 | Game Center sandbox test | Device | Blocked by B1 |
| B3 | Art and audio decision | Decision | Open |
| B4 | App icon for Release builds | Code | Blocked by B3 |
| B5 | Privacy manifest | Code | Open |
| B6 | Export compliance declaration | Code | Open |
| B7 | First TestFlight build | Apple developer account | Blocked by B1–B6 |
| B8 | App Store listing | Apple developer account | Open |
| B9 | Final comparison with the original | Device | Open |

## Hardware checks

| ID | Item | Needs | Status |
|---|---|---|---|
| H1 | Physical game controller | Device | Open |
| H2 | GPU and battery measurements | Device | Open |
| H3 | iPhone Duo unfolded display | Device | Parked |

## Parity differences

Small differences from the original found in the parity review of 2026-12-13, none in the game's numbers.

| ID | Item | Needs | Status |
|---|---|---|---|
| P1 | Pay rewards when a new game starts | Code | Open |
| P2 | Rank recalculated from the lifetime score at launch | Code | Open |
| P3 | Control-scheme swipe and continuous fire | Decision | Open |
| P4 | Second finger landing in the same touch | Code | Open |
| P5 | Instant transitions: resume, armory exit, pause screen | Decision | Open |
| P6 | Armory ammunition row starts with the bomb | Code | Open |
| P7 | Buy popup details | Code | Open |
| P8 | Map list row height | Code | Open |
| P9 | Defeat transition look | Code | Open |
| P10 | One set of difficulty names | Decision | Open |

## Verification

Behaviour to compare against the original in play.

| ID | Item | Needs | Status |
|---|---|---|---|
| V1 | Flame weapon hit area | Device | Open |
| V4 | Collapsing canopy hittable after landing | Device | Open |
| V5 | Next wave while paused | Device | Open |
| V6 | When the menu shows "Time Played" | Device | Open |

## Tooling and tests

| ID | Item | Needs | Status |
|---|---|---|---|
| T1 | UI test reliability under parallel runs | Code | Open |
| T2 | Landscape iPad screenshots in the automated run | Code | Open |

## Ideas

Not committed to.

- iCloud sync of saved progress across iPhone and iPad
- Localization beyond English

---

<sub>Back to the [showcase](README.md).</sub>
