---
title: The nightly invoices
summary: Every night, walk every purchase of the day and bill it, fast. A composed need, two vertices then two others, and the deadline is throughput, not latency.
---

Every night, the billing job walks every purchase of the day, reads each
one in full, and generates its invoice. All the data, complete objects,
and it had better be done by morning. That sounds like the triangle's
nightmare: volume, completeness and speed in one job.

It is two reads, composed. The first lists what must be billed: many
purchases, quickly, as a thin list of references. Volume and speed, no
completeness. The second takes each purchase and generates its invoice:
the whole object, handled fast, one at a time. Completeness and speed,
no volume. No single read in the pipeline ever carries three vertices.

The deadline is real, and it is the other speed. If the nightly run
takes more than 24 hours, you are in genuine trouble. But that budget is
throughput, the total work per night, not the latency of any read, and
[the article](../) is explicit that the speed vertex means latency. You
do get one night of grace a year, when the clocks fall back and hand the
job a 25-hour day.

The composed shape is also just better engineering. The second phase
parallelizes, so a hundred times more invoices does not mean a hundred
times more night. The three-vertex monolith it replaced would be capped
by whatever its one technology could serve.
