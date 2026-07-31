---
title: The offline sync
summary: Pulling everything to the device before going offline looks like all three vertices at once. It is two different syncs wearing one name, and neither needs more than two.
---

The objection sounds airtight. A mobile app that works offline must pull
the data down first, all of it, complete, and the user is standing right
there. Completeness, volume and speed on one progress bar.

Except "the sync" is two different reads wearing one name. The full sync
takes everything, whole, and nobody expects it to be quick. Steam copying
a library of game saves runs for minutes, and nobody files a bug. That
read is completeness and volume, with its own slow clock, openly accepted.

The delta sync is the fast one, and look at what paid for the speed.
Completeness stays: every change since last time is taken into account.
What shrank is the volume. Only the differences travel, and the list of
deltas is the volume dimension, cut down to almost nothing.

That is the speed clause of [the article](../) in action. Fast and slow
are comparisons, not values, and turning a full sync into a delta sync is
precisely the design decision that moves a read from the slow clock to
the fast one. Two syncs, two clocks, two vertices each.
