# Written on the Wall II, Conjecture 66: a 37-vertex counterexample in Lean 4

Graffiti.pc Conjecture 66 bounds the forest number of a connected graph `G` below by
`2 * ceil(em(complement G) / avgdeg(G))`. Under both readings of the even mode `em` and with the
ceiling replaced by a floor, it fails at one graph: twelve disjoint triangles and a hub joined by
one edge to one vertex of each triangle (37 vertices, 48 edges, forest number 25, right-hand sides
28 and 26).

[`Wowii66Challenge.lean`](Wowii66Challenge.lean) holds the four statements and their definitions
(as in google-deepmind/formal-conjectures, `WrittenOnTheWallII.GraphConjecture66`);
[`Wowii66Solution.lean`](Wowii66Solution.lean) proves them. Mathlib only. Licence: Apache-2.0.

Made by SLIME.
