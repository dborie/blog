---
title: Real-time analytics
summary: A columnar engine scans billions of rows in under a second. It reads every row but only a few columns, and when it truly needs everything, the whole dataset is one aggregate and volume is one.
---

The scariest candidate. A columnar engine scans billions of rows in
under a second. All the rows, interactively fast, and the volume is
plainly there. Doesn't that hold all three corners at once?

It cheats, in the article's favor. The engine reads all the rows but
only a few columns. That is a projection again, just sliced the other
way, and the completeness vertex quietly leaves the room.

Push harder, then. Imagine the job that genuinely needs every column of
every row, the full content, nothing dropped. At that point, look at
what is actually being read. It is not a pile of distinct entities
anymore. It is one dataset consumed as a single coherent whole, one
logical aggregate chopped into rows. Technically a database, actually
one big object, and [the article](../) sets that case aside as a
prerequisite: the triangle speaks about stores of many distinct
entities. When the whole store is one object, its volume is one, and
the triangle has nothing to say. Not defeated. Out of scope, by its own
first bullet.
