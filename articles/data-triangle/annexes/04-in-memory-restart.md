---
title: The in-memory restart
summary: An engine must load its whole dataset before it can serve. Two clocks in one product, and when the slow one is not acceptable, engineers manufacture the deferral rather than serve three vertices.
---

A pricing engine, a feature-flag service, any in-memory system: it must
load its entire dataset before it can answer anything. Until it has
loaded, it is down. Everything, whole, and fast, or so it seems.

Split the clocks. In nominal operation the engine answers from memory:
completeness and speed on its loaded state, the fast clock, the case the
system was built for. At restart it performs a loading read: complete and
voluminous, and slow relative to the nominal clock. Everybody accepts
that slowness because restarts are rare, and because it is bounded. A
warm-up of minutes is life. Three days is an incident.

The telling part is what happens when that slowness stops being
acceptable. Nobody responds by building a loader that serves all three
vertices. Engineers manufacture the deferral instead: blue-green
deployments, warm-up out of traffic, the new instance loading quietly
while the old one keeps serving. When a need threatens to demand all
three, the need gets redrawn until it drops one. That reflex is the
triangle, applied by people who never heard of it.
