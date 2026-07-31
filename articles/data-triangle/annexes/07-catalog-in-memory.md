---
title: The catalog in memory
summary: Loading the whole catalog at startup to compute on it. Whether that is a need depends on what the elements are, independent units or parts of one computation.
---

An application loads its entire catalog, or its entire graph, into
memory at startup, and computes on it all day. Everything, resident,
always. Surely that is a need for the whole pile, whole and fast?

It depends on what the elements are, and the question splits the case in
two. If they are independent units, products browsed one at a time,
nodes consulted individually, then this is a pile, and loading it whole
was a comfort, not a need. Pagination and lazy loading were available
the entire time. The triangle was never challenged, someone just took
the convenient shortcut, which is fine, right up until the pile grows.

If the elements are parts of one coherent computation, a graph that only
means something traversed whole, then this is an aggregate. Completeness
and speed, perfectly legitimate, no volume in sight. And then
[[annex:06-unbounded-aggregate]] applies in full: that aggregate had
better stay bounded, or the design has a problem the triangle is
precisely built to expose.
