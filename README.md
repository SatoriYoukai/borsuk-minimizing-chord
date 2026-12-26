# Five-part Borsuk partitions from a minimizing diameter chord in four dimensions

Siyuan Li

Let $X$ be a compact subset of Euclidean four-space of diameter one.
For each diameter chord $xy$ measure the distance from the centre of a
smallest enclosing ball to the nearest point in the ambient space
at distance at least one from both $x$ and $y$.

**If some minimizing chord joins two points that are each other's
unique farthest points, $X$ admits a partition into at most five sets
of strictly smaller diameter.** It suffices in particular that both
ends of such a mutually unique pair lie on the smallest enclosing sphere.

The chord may be a limit of other minimizing chords. Both endpoints may
be limits of points with infinitely many diameter neighbours. Section 10
of the [paper](main.pdf) gives an example with five supporting points.

## Scope and proof

- Theorem 1 allows any centre $o$ with $|x-o|^2\le0.36635$ for every
  $x\in X$. Its proof is self-contained, including the finite arithmetic
  bounds in Section 8.
- Corollary 2 removes the radius restriction at the circumcentre using
  [Xiang, Theorem 1.1](https://hexagonmath.org/pdf/2612.02070v1)
  for squared circumradius at least $0.36635$.
- Theorem 3 gives a local extension criterion. Four closed quadrants of
  a plane projection and one open set can separate all diameter pairs
  away from the two endpoints while allowing distances tending to one.
  Sections 2–7 use finite trees of nearly diametral pairs to obtain
  five compact pieces under the stated local hypotheses.

An arbitrary diameter chord with mutually unique endpoints need not
minimize the objective. The result leaves the general four-dimensional
Borsuk problem open.

## Reproduction

The [LaTeX source](main.tex) contains the proof and the bibliography.
Theorem 1 requires no external data or numerical software. To rebuild
the paper, run the following command in this directory.

~~~sh
tectonic main.tex
~~~

## Disclosure

Siyuan Li organized the research and set the goals and acceptance
criteria. OpenAI Codex with GPT models developed the proofs, wrote the
manuscript and conducted the internal reviews. There has been no
independent human verification. We make no priority claim.
