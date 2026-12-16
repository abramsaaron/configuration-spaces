# Embedding configuration spaces in R³

Notes from a planning discussion (2026-12-16) on when the discrete configuration
space of 2 robots on a graph embeds in R³ without self-intersection, and how to
find such an embedding. These spaces are 2-dimensional square complexes.

We care mainly about the **ordered** case; the unordered case is usually
impossible (see below).

## General background

- **Decidable.** Matoušek, Sedgwick, Tancer, Wagner, *Embeddability in the
  3-sphere is decidable* (SoCG 2014; J. ACM 2018) give an algorithm for 2- and
  3-dimensional complexes. It relies on normal surface theory and 3-manifold
  recognition, has never been implemented, and is astronomically slow.
- **NP-hard.** de Mesmay, Rieck, Sedgwick, Tancer, *Embeddability in R³ is
  NP-hard* (SODA 2018; J. ACM 2020).
- **No algebraic test.** The van Kampen obstruction handles 2-complexes in R⁴;
  there is no analogue for R³ (codimension 1 is much harder).
- Nothing specific to graph configuration spaces is known to us.

So the practical plan is: cheap tests that rule embedding out, then a search
that tries to construct one.

## Cheap obstructions (any complex)

1. **Vertex links must be planar.** A small sphere around a vertex meets the
   complex in the vertex's link, so every link must embed in S².
2. **H₁ must be torsion-free.** A regular neighbourhood is a 3-manifold in S³,
   and Alexander duality forces its H₁ to be free. Computable via Smith normal
   form.
3. **No closed non-orientable surface as a subcomplex** (a weaker form of 2).

### Why the unordered case usually fails

Ko and Park (*Characteristics of graph braid groups*, 2012) show H₁ of the
unordered configuration space has ℤ/2 torsion exactly when the graph is
non-planar (exact statement to be checked). For 2 robots on a simple graph the
discrete complex is homotopy equivalent to the full space (Abrams;
Prue–Scrimshaw), so by test 2 the unordered space of a non-planar graph never
embeds. Example: unordered K₅ is a closed non-orientable surface; ordered K₅ is
a closed orientable surface of genus 6, which does embed.

## The ordered case

### The topological space never embeds; only the discrete one can

If a graph has two vertices of degree ≥3, the topological configuration space
near the configuration with the robots on those vertices looks like
(cone on 3 points) × (cone on 3 points) = cone on K₃,₃, which is not
embeddable. The discrete complex can only embed because it deletes cells.

### Exact vertex-link rule

For an ordered pair of distinct vertices (u, v):

- **a** = number of edges at u not going to v
- **b** = number of edges at v not going to u
- **k** = number of common neighbours of u and v

The link at (u, v) is K_{a,b} with a matching of size k removed: edges e at u
and f at v span a square iff their closures are disjoint, and each common
neighbour w kills exactly the pair (uw, vw).

From E ≤ 2V − 4 for planar bipartite graphs, plus drawing the remaining cases by
hand, **the link is planar exactly when**:

| condition                    | link                          |
|------------------------------|-------------------------------|
| min(a, b) ≤ 2                | always planar                 |
| {a, b} = {3, 3} and k ≥ 1    | planar (k = 3: hexagon)       |
| {a, b} = {3, 4} and k ≥ 2    | planar                        |
| {a, b} = {3, 5} and k = 3    | planar                        |
| {a, b} = {4, 4} and k = 4    | planar (cube graph)           |

Every other pair has a non-planar link, so the complex cannot embed.

Consequences:

- Two vertices of degree ≥3 at distance ≥3 → fails (k = 0 gives a K₃,₃ link).
- Two non-adjacent vertices of degree ≥5 → fails. Even adjacent, two vertices
  of degree ≥6 → fails.
- K₅ passes: every pair has a = b = 3, k = 3, so every link is a hexagon and the
  complex is a surface. Same for K₃,₃.
- **Subdivision hurts.** Subdividing pushes vertices apart and removes the
  matching edges that make links planar. Embeddability is not a homotopy
  invariant, so work with the coarsest graph, not an Abrams-subdivided one.

This is a few lines of arithmetic per vertex pair and probably explains most of
the possible/impossible pattern observed so far.

### When every link passes

1. **Rotation systems are mostly forced.** A 3-connected planar graph has a
   unique drawing on the sphere up to mirror image (Whitney). Hexagons, the
   cube graph and the cases above are mostly cycles or 3-connected, so at each
   vertex the only choice is an orientation ±.
2. **Consistency is a ℤ/2 linear system.** Each edge of the complex lies on some
   squares, and both endpoints see those squares in a cyclic order.
   - If the two orders differ even up to reversal, the complex fails.
   - Otherwise the edge imposes sign(p) = ±sign(q).
   - Solvable in linear time, like an orientability check.

   Links with several drawings (2-connected pieces, longer cycles with chords)
   add finitely many choices; an SPQR tree enumerates them.
3. **Thickening.** A consistent choice yields a 3-manifold neighbourhood N; the
   complex embeds iff some such N embeds in S³. Hard in general, but our
   complexes are small:
   - If every link is a cycle, the complex is a surface. Closed orientable
     surfaces and all surfaces with boundary embed.
   - Otherwise, build N, examine its boundary surfaces, and reason directly.
   - Or go straight to a geometric layout constrained by the rotation system
     (cf. "repulsion for making squares non-overlapping" in `todo.org`), then
     verify exactly that no two squares intersect. A passing layout is a proof
     of embeddability.

### H₁ torsion probably won't help

We believe the ordered two-particle configuration space has torsion-free H₁ for
every graph (Barnett–Farber for planar graphs, Farber–Hanbury for non-planar);
to be checked.

### Layout idea: symmetric embeddings

Swapping the two robots is a free involution on the ordered space. The map
x ↦ −x is free on R³ away from the origin, so we could look for layouts
symmetric under it. That would display the ordered space as a double cover of
the unordered one and halve the layout search.

## Next steps

1. Run the vertex-link rule over the graph catalog; list the graphs that pass.
2. For those, solve the ℤ/2 rotation-system consistency.
3. Examine the survivors one by one (thickening or constrained layout).
