<!-- Generated from the development repository's backlog. Edits made here are overwritten. -->

# Backlog

The work that remains before the Air Assault rebuild can ship, and what is parked for later. This page is
regenerated with every development update; the technical notes behind each item stay in the development
repository.

**Priority** runs from P0 (first; everything waits on it) through P1 (next) and P2 (worth doing, not
blocking) to P3 (parked). **Needs** shows what an item waits on: the Apple developer account, a physical
device, a decision, or only code. **Status** is Open, Blocked (by another item) or Parked.

## Release blockers

What stands between the rebuild and a TestFlight build.

| ID | Item | Priority | Needs | Status |
|---|---|---|---|---|
| B1 | Game Center setup in App Store Connect | P0 | Apple developer account | Open |
| B2 | Game Center sandbox test | P1 | Device | Blocked by B1 |
| B3 | Rights to ship the original art and audio | P0 | Decision | Open |
| B7 | First TestFlight build | P1 | Apple developer account | Blocked by B1, B2, B3 |
| B8 | App Store listing | P1 | Apple developer account | Open |
| B9 | Final comparison with the original | P1 | Device | Open |

## Hardware checks

| ID | Item | Priority | Needs | Status |
|---|---|---|---|---|
| H2 | GPU and battery measurements | P1 | Device | Open |
| H4 | High-resolution art | P1 | Device | Open |
| H1 | Physical game controller | P3 | Device | Parked |
| H3 | iPhone Duo unfolded display | P3 | Device | Parked |

## Verification

Behaviour to compare against the original in play.

| ID | Item | Priority | Needs | Status |
|---|---|---|---|---|
| V1 | Flame weapon hit area | P1 | Device | Open |
| V4 | Collapsing canopy hittable after landing | P1 | Device | Open |
| V5 | Next wave while paused | P1 | Device | Open |
| V6 | When the menu shows "Time Played" | P1 | Device | Open |

## Tooling and tests

| ID | Item | Priority | Needs | Status |
|---|---|---|---|---|
| T1 | UI test reliability under parallel runs | P2 | Code | Open |
| T2 | Landscape iPad screenshots in the automated run | P2 | Code | Open |

## Ideas

Not committed to.

- iCloud sync of saved progress across iPhone and iPad
- Localization beyond English

---

<sub>Back to the [showcase](README.md).</sub>
