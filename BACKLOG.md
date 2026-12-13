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

## Verification

Behaviour to compare against the original in play.

| ID | Item | Needs | Status |
|---|---|---|---|
| V1 | Flame weapon hit area | Device | Open |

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
