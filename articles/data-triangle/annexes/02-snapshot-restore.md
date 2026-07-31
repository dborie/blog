---
title: The snapshot and the restore
summary: Carrying a full coherent state away, or bringing a system back from a backup. Both read everything, and neither is fast on the interactive clock.
---

Two objections, one shape. "I need a complete, coherent state on my
laptop before the plane takes off." And "a restore has to be fast, and it
reads the entire backup."

The snapshot first. You pack your suitcase before leaving, not in the
elevator. The state is prepared while the network is still there, whole
and coherent, and the preparation takes what it takes. Completeness and
volume, on the slow clock, by everyone's agreement. If freshness at the
last minute matters, the delta of [[annex:01-offline-sync]] takes over,
and it trades volume away instead.

The restore is the same read pointed the other way, with one word doing
a lot of smuggling. A restore should be "fast", certainly. Fast compared
to what? To a normal backup cycle, to rebuilding by hand, to yesterday's
outage. Minutes instead of hours is a triumph. Nobody means fast the way
a click is fast, and the operation is exceptional and bounded. Speed
relative to the operation, not latency.

Both cases keep completeness and volume and hand back the speed vertex.
The third corner was never in the room.
