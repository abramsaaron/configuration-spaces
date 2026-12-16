# Transcript: embedding configuration spaces in R³

Chat with Claude (Claude Code), 2026-12-16. Summary: [embedding-in-R3.md](embedding-in-R3.md).

Tool calls (reading the repo's file list, git log and `notes/`) are omitted.

---

## User

For each graph, we are interested in producing a layout of its configuration space that is embedded in R3 (non-self-intersecting). This is not always possible, and we don't know of an algorithm to determine when it is possible. Even when it is possible, we also don't know how to generate that embedded layout. Do you know of an algorithm to determine when it is possible? We are just planning; don't write any code.

## Claude

**Short answer:** an algorithm exists, but it's useless in practice. Your configuration spaces (2 robots) are 2-dimensional square complexes, so the question is whether a finite 2-complex embeds in R³.

### What's known in general

- **It's decidable.** Matoušek, Sedgwick, Tancer and Wagner, *"Embeddability in the 3-sphere is decidable"* (SoCG 2014; J. ACM 2018), give an algorithm for 2- and 3-dimensional complexes. It relies on normal surface theory and 3-manifold recognition, and nobody has implemented it. Its running time is astronomical.
- **It's NP-hard.** de Mesmay, Rieck, Sedgwick and Tancer, *"Embeddability in R³ is NP-hard"* (SODA 2018; J. ACM 2020).
- **There's no neat algebraic test.** For 2-complexes in R⁴ there is the van Kampen obstruction. R³ has no counterpart, because codimension 1 is much harder.

I don't know of any result specific to graph configuration spaces. So a practical plan is cheap tests that rule embedding out, followed by a search that tries to build one.

### Cheap tests that rule out an embedding

1. **Every vertex link must be planar.** In an embedding, a small sphere around each vertex meets the complex in that vertex's link, so each link must be a planar graph. In the discrete ordered space, the link at vertex (u,v) is a bipartite graph:
   - One side is the edges at u that avoid v.
   - The other side is the edges at v that avoid u.
   - Two of these are joined when their far endpoints differ. The result is a complete bipartite graph with a matching removed.

   This is a quick local planarity check for each vertex. Since a planar bipartite graph has at most 2V − 4 edges, high-degree pairs (u,v) fail fast.

2. **H₁ of the complex must have no torsion.** A thickened neighborhood of the complex is a 3-manifold inside S³, and Alexander duality forces its H₁ to be torsion-free. Smith normal form over ℤ makes this cheap to compute. It ties in with a result about your unordered toggle:
   - Ko and Park (*"Characteristics of graph braid groups,"* 2012) show that H₁ of the unordered configuration space has torsion (ℤ/2) exactly when the graph is non-planar. Please check the exact statement before relying on it.
   - With 2 robots on a simple graph, the discrete complex is homotopy equivalent to the full configuration space (Abrams; Prue–Scrimshaw).
   - So the unordered space of any non-planar graph cannot embed. Unordered K₅ is a closed non-orientable surface, while ordered K₅ is a closed orientable surface of genus 6, which does embed.

3. **No subcomplex may be a closed non-orientable surface**, or more generally have torsion in its own H₁. This is a weaker test than #2 but sometimes easier to see.

### Building an embedding when the tests pass

The idea is the 2-complex version of finding a planar embedding of a graph:

1. **Choose a rotation system.** For each vertex, pick a drawing of its link on the sphere. This fixes a cyclic order of the squares around every edge, and the orders seen from an edge's two endpoints must agree. This is a finite search, suited to backtracking or a SAT solver.
2. **Thicken.** A consistent rotation system gives a 3-manifold neighborhood of the complex. The complex embeds in R³ exactly when some such neighborhood embeds in S³. Testing that is the hard part in general, but it's often easy to see by hand for specific examples.
3. **Realize it geometrically.** Use the chosen rotation system as constraints on the force-directed layout, for example with the "repulsion for making squares non-overlapping" idea already in your todo. Then check exactly that no two squares intersect. A layout that passes is proof of embeddability, which matters because nothing else is practical to verify.

The gap is complexes that pass every cheap test but where the search finds nothing. In those cases you won't know for sure either way, and I don't know of a practical tool that settles them.

If it would help, I can list which graphs in your catalog fail tests 1 or 2. That would show how often the hard case actually arises.

---

## User

We care about the ordered case, because we know it is usually impossible for the unordered case.

## Claude

For ordered configuration spaces the local test already decides most cases, and when it passes, the rest of the problem is much more tractable than the general one.

### The ordered case is mostly decided locally

The topological configuration space of any graph with two vertices of degree ≥3 never embeds. Near a configuration with the two robots on those vertices, the space looks like (cone on 3 points) × (cone on 3 points), which is a cone on K₃,₃. So only the discrete square complex can embed, because it deletes some cells.

Take an ordered pair of distinct vertices (u,v):

- **a** is the number of edges at u that don't go to v.
- **b** is the number of edges at v that don't go to u.
- **k** is the number of common neighbours of u and v.

The link at (u,v) is K_{a,b} with a matching of size k removed. Each common neighbour w kills the pair (uw, vw), because those two edges share the endpoint w. Planar bipartite graphs satisfy E ≤ 2V − 4, and the few cases that edge count leaves open can be drawn by hand. That gives an exact rule.

**The link at (u,v) is planar exactly when:**
- min(a,b) ≤ 2, or
- {a,b} = {3,3} and k ≥ 1, or
- {a,b} = {3,4} and k ≥ 2, or
- {a,b} = {3,5} and k = 3, or
- {a,b} = {4,4} and k = 4 (the link is then the cube graph).

Every other pair has a non-planar link, so the complex cannot embed. Some consequences:

- If two vertices of degree ≥3 are at distance ≥3, the complex fails (k = 0 gives a K₃,₃ link).
- Two vertices of degree ≥5 that aren't adjacent always fail. Even adjacent, two vertices of degree ≥6 fail.
- K₅ passes: every pair has a = b = 3 and k = 3, so each link is a hexagon and the complex is a surface. The same holds for K₃,₃.
- **Subdividing the graph hurts.** It pushes vertices apart and kills the matching edges that make links planar. Embeddability is not a homotopy invariant, so you need the coarsest graph, not one subdivided in Abrams' sense.

This check is a few lines of arithmetic per vertex pair. It probably explains most of the "possible / impossible" pattern you've seen.

### When every link passes, the global question is far smaller

1. **The rotation systems are usually forced.** A 3-connected planar graph has only one drawing on the sphere, up to a mirror flip (Whitney's theorem). Hexagons, the cube graph and the cases above are mostly cycles or 3-connected. So at each vertex the only choice is an orientation, ±.
2. **Consistency becomes a ℤ/2 system.** Each edge of the complex lies on some squares. Both endpoints of the edge see those squares in a cyclic order.
   - If the two orders aren't the same up to reversal, the complex fails.
   - Otherwise the edge imposes a constraint: sign(p) = ±sign(q).
   - Solving these is linear-time, like checking whether a surface is orientable.

   Links with several drawings (cycles of length ≥4 with extra chords, 2-connected pieces) add a finite set of choices. An SPQR tree enumerates them.
3. **A consistent choice gives a thickened neighbourhood N,** which is a 3-manifold, and the complex embeds exactly when some such N embeds in S³. This is still the hard step in theory. Your complexes are small, though, so a few routes are practical:
   - If every link is a cycle, the complex is a surface. A closed orientable surface always embeds, and so does any surface with boundary.
   - Otherwise, build N, look at its boundary surfaces, and reason about it directly.
   - Or skip straight to a geometric realization constrained by the rotation system, then check exactly that no two squares intersect. A layout that passes proves the complex embeds.

**H₁ torsion probably won't help here.** I believe the ordered two-particle configuration space has torsion-free H₁ for every graph (Barnett–Farber for planar graphs, Farber–Hanbury for non-planar ones), but please check that.

**Possible layout idea:** swapping the two robots is a free involution on the ordered space. The map x ↦ −x is free away from the origin, so you could look for layouts that are symmetric under it. That would show the ordered space as a double cover of the unordered one, and it also halves the layout search.

**Suggested next step:** run the link rule over your graph catalog. The graphs that pass are the only candidates, and I expect that list to be short enough to handle one by one with steps 1–3.

---

## User

Please capture this discussion as a Markdown file in this project

## Claude

Written for: you and your collaborators on this project.

I saved the discussion to `notes/embedding-in-R3.md`, next to your other planning notes. It covers:

- the general results (decidable, NP-hard, no practical algorithm)
- the cheap tests that rule out an embedding
- why the unordered case usually fails
- the vertex-link rule for the ordered case, with its table of conditions
- the three steps for building an embedding when every link passes
- next steps

Two claims are still marked "to be checked" because I'm citing them from memory: Ko–Park's torsion result, and torsion-free H₁ in the ordered case. I haven't committed the file.

---

## User

That's good, but I actually want a full transcript of this chat as well. Put it next to the summary doc.

## Claude

Saved this transcript as `notes/embedding-in-R3-transcript.md`.
