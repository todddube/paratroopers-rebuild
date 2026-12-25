# The real story: 29 days, about 14 hours

> A fan rebuild of "Paratroopers: Air Assault" by Todd Dube, made together with Claude, Anthropic's AI coding partner.
> Based on "Paratroopers: Air Assault" © 2010 Software Factory. All rights reserved by the original publisher.

**The work started on November 27, 2026. That is 29 days ago, counting that first day.** In that time the rebuild went
from two old app files and no source code to a game running on a real iPhone and a real iPad.

## The numbers

| | |
|---|---|
| Started | November 27, 2026 |
| Days since we started | **29** |
| Days with any work done | **9** |
| Active time, you and Claude together | **about 14 hours** (13.6, measured) |
| Sessions with Claude | 10 |
| Helper agents Claude ran in parallel | about 50 |
| Commits | 45 |

"Active time" adds up the gaps between messages in the session logs and ignores any pause longer than 30 minutes, so
it counts building, testing and thinking, and not sleep or a day off. It leaves out time spent playing on the devices,
setting up Apple's tools and working out the rights question, and it leaves out the helpers' parallel work.

## Why days and hours tell different stories

The calendar says three weeks. The clock says fourteen hours. Both are true, and the gap between them is the story:

- **The big push was fast.** The first three days (27 to 29 November) held under seven active hours. Reading the
  original game, writing down how it behaves, and building a playable version all happened there, because Claude
  split the reading across about thirty helpers at once.
- **Then came the slow, careful part.** Everything after that was checking: two full comparisons against the original,
  an iOS review, polish, sound fixes found while testing, and getting ready to ship. That is spread over six more
  working days with long pauses between, because real devices, real play and real decisions take a human.
- **What is left is waiting, not typing.** Game Center needs an Apple account setup, and the art and sound are shared here as
  a credited record without the original publisher's permission, so a reply from them is still the thing we want most. Neither is quick, and neither is code.

## What the hours bought

A game that plays like the 2010 original, on iPhone and iPad, with a few clearly marked improvements; a detailed
written record of how the original behaves; and a long list of automated tests that keep the rebuild honest. See the
[main page](README.md) for the game and the [backlog](BACKLOG.md) for what is left.

## What it took from each side

Todd chose the goal, made every call about taste and permission, played the game on real devices and said what felt
wrong. Claude did the reading, the writing, the testing and the bookkeeping, and asked before anything that was the
owner's to decide. Neither could have done it alone at this pace.
