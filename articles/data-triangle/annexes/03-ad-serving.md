---
title: The ad server
summary: Answer in under 100 milliseconds, and the right answer depends on every active campaign. But searching through everything is not reading everything, and the request returns one ad.
---

This one arrives in its strongest form. An ad request must be answered in
under 100 milliseconds. The correct answer depends on the totality of the
active campaigns, because missing one campaign means answering wrong. And
campaigns accumulate without a ceiling. Complete, unbounded, synchronous.
All three, on paper.

The volume vertex is the one that is not actually there. The request
searches through every campaign, but it retrieves one ad. Searching
through everything is not reading everything. It is exactly what an index
is built to do, and the article's own registry list works the same way:
the query considers ten million companies and returns a page.

The completeness that remains lives somewhere else, on another clock. The
matching index is built ahead of time, in the background. That build read
is complete and voluminous and slow, and no user request ever waits on
it. The serving read then touches a slice of the finished index. Speed,
nothing else.

One workload, two reads. The build read takes completeness and volume on
the slow clock. The serving read takes speed on the fast one. Nobody ever
served three vertices in a single read.
