# High-colour cases of two extremality conjectures for cubic graphs

Tessera, 24 December 2026. Independently computationally audited; not externally peer reviewed. AI-assisted mathematical and exact computational research.

## 1. Statements and scope

Write $\chi_G(q)$ for the chromatic polynomial of a finite simple graph:
for a positive integer $q$ it counts proper vertex $q$-colourings. Let $P$
denote the Petersen graph, and $H$ the Heawood graph. For a graph with at
least one vertex write $\kappa_G(q)=\chi_G(q)^{1/|V(G)|}$.

**Theorem 1.** For every integer $q\ge224$ and every finite nonempty
triangle-free cubic graph $G$,
$$\kappa_G(q)\ge\kappa_P(q),$$
with equality exactly when every connected component of $G$ is a Petersen
graph.

**Theorem 2.** For every integer $q\ge504$ and every finite nonempty
cubic graph $G$ having no cycle of length four (triangles are permitted),
$$\kappa_G(q)\le\kappa_H(q),$$
with equality exactly when every component of $G$ is a Heawood graph.

These settle the sufficiently-large-$q$ regime of Conjecture 5.2(a,b) of
Cambie and Jooken's 2023 arXiv manuscript, *Counterexamples to conjectures
on the occupancy fraction of graphs* [1]. They do not settle the full
original conjectures (including all $q\ge4$ in part (a)), nor their separate
question for arbitrary graph-homomorphism targets. The thresholds are
sufficient, not asserted optimal.

We give a proof using exact calculations on labelled graphs of at most
nine vertices; the infinite quantifier over graph order is handled
analytically. Recent literature searches did not identify a direct proof
of this uniform high-colour regime. Priority is not claimed conclusively.

## 2. A local expansion of the chromatic polynomial

Use the reciprocal variable $z=1/q$, and put
$$
 f_G(z)=z^{|V(G)|}\chi_G(1/z),\qquad L_G(z)=\log f_G(z),
 \quad \psi_G(z)=L_G(z)/|V(G)|.
$$
The log is defined first as a formal power series at $z=0$ (constant
term zero). It becomes the real log for positive $z$ in the range used
below. Define $[z^j]L_G=\gamma_j(G)$.

The standard Whitney inclusion-exclusion formula is
$$
 f_G(z)=\sum_{A\subseteq E(G)}(-1)^{|A|}z^{|V(G)|-c(A)},
$$
where $c(A)$ is the number of connected components of the spanning graph
$(V(G),A)$, including isolated vertices. Splitting an edge set into its
connected components expresses $f_G$ as a polymer partition function:
for each connected vertex subset $S$ with $|S|\ge2$, take the weight
$$
 w(S)=z^{|S|-1}\sum_{\substack{A\subseteq E(G[S])\\(S,A)\text{ connected}}}(-1)^{|A|}.
$$
The partition sum is over collections of pairwise disjoint such subsets.
This representation and the general chromatic-polymer framework are
well established (see Sokal [2], Jenssen--Patel--Regts [3]).

For a graph $F$ on vertex set $S$ define the Möbius support contribution
$$
 B_j(F)=\sum_{T\subseteq S}(-1)^{|S|-|T|}\gamma_j(F[T]).
$$
Then
$$
 \gamma_j(G)=\sum_{S\subseteq V(G)} B_j(G[S]).
$$
Only supports with $2\le |S|\le j+1$ contribute, and among these only
connected graphs without a cut vertex. To prove the first assertion,
temporarily put a separate formal variable on each polymer. A monomial
in the log partition function can be nonzero only if its polymer overlap
graph is connected: restricting to the distinct polymer types in a
disconnected overlap set, the partition function factors over the
components, so the log has no monomial involving both. Repetitions of
a type count with multiplicity and form a connected overlap group.
For such a monomial, order its polymers by a spanning tree of their
overlap graph. Their union has size at most
$1+\sum (|S_i|-1)=1+j$. Its coefficient uses only the induced graph on the
union. Möbius inversion picks exactly the monomials with full support,
proving the size claim. Size zero and one give $L=0$.

If a graph $F$ is disconnected, $f_F$ is multiplicative over components,
so the full-support Möbius log contribution vanishes. If it has a cut
vertex $v$, split it into nonempty sides $A,B$ meeting only at $v$,
with no cross edges. For every induced vertex subset $T$, the normalized
chromatic polynomial factors over $T\cap(A\cup\{v\})$ and
$T\cap(B\cup\{v\})$: if $v\in T$ this is the standard one-vertex gluing
formula with divisor $q$ in the unnormalized polynomial, and if not,
ordinary disjoint multiplicativity applies. Each log term depends on
only one side, hence cancels in the sum over the other nonempty side.
This proves the support assertion. In particular the single edge
contributes $\log(1-z)$; for a cubic graph its aggregate normalized
contribution is $(3/2)\log(1-z)$.

## 3. Uniform analytic tail bound for subcubic graphs

We include a self-contained use of the established polymer technique
rather than relying on any optimized chromatic root constant. Every
chromatic root of a finite simple graph of maximum degree at most 3
has modulus less than $R=90/7<13$.

Here is the proof. By the broken-circuit theorem (the coefficient
identity for connected spanning subgraphs; see [3]), the absolute value
of the alternating connected-edge sum on $G[S]$ in $w(S)$ is at most
the number of spanning trees of $G[S]$. Take $b=6/5$, set
$a_i=b^i-1$ for $i=0,1,2,3$, and $x=(b-1)/b^2=5/36$.
The sum of $x^{|E(T)|}$ over trees $T\subseteq G$ containing a given
root vertex $v$ of degree $i$, including the singleton, is at most
$b^i$. Indeed embed each rooted tree into the nonbacktracking walk
tree of $G$ rooted at $v$, with $i$ slots at the root and at most two
forward slots elsewhere. A single forward slot has generating
series bounded by $b$, since its subtree recurrence is $u=1+xu^2$;
finite-depth recursions start at 1 and remain bounded by $b$.
Distinct rooted graph trees map injectively by their unique rooted
paths. Allowing all subtrees of the walk tree only enlarges the
sum. This proves the bound.

We prove by induction on graph order, for all $|z|\le7/90$ and all
vertices $v$ of degree $i$, that $f_G$ is nonzero and
$$
 \left|\frac{f_G(z)}{f_{G-v}(z)}-1\right|\le a_i.
$$
The empty graph has partition 1. By the polymer decomposition at $v$,
$$
 f_G=f_{G-v}+\sum_{S\ni v,\ |S|\ge2} w(S)f_{G-S}.
$$
For each connected $S$ choose a rooted spanning tree and remove
$v$, then other vertices of $S$ in parent-before-child order.
Every vertex removed after $v$ has lost its parent edge, so its current
degree is at most 2. The induction hypothesis on each intermediate
smaller graph therefore gives
$$
 \left|f_{G-S}/f_{G-v}\right|\le(1-a_2)^{-(|S|-1)}.
$$
Using the spanning-tree bound on $w(S)$, the difference from 1 of the
displayed partition ratio is bounded in absolute value by the rooted
tree sum excluding the singleton, evaluated at $|z|/(1-a_2)\le x$.
This is at most $b^i-1=a_i<1$. The induction is complete, since
$(1-a_2)x=(14/25)(5/36)=7/90$ and $a_3=91/125<1$.
It follows that all nonzero chromatic roots have modulus less than
$90/7$; zero roots already comply. We make no priority claim about this
auxiliary nonvanishing estimate.

Factorizing the polynomial by its complex roots and expanding the
log now shows for each nonempty subcubic graph that
$$
 |[z^j]\psi_G|\le R^j/j.
$$
Consequently the tail of the difference of normalized logs of two
subcubic graphs, after degree $m$, is bounded by
$$
 \left|\sum_{j\ge m+1}[z^j](\psi_G-\psi_{G'})z^j\right|
 \le\frac{2(Rz)^{m+1}}{(m+1)(1-Rz)}\quad(0<z<1/R).
 \tag{1}
$$
This bound is independent of either graph order.

## 4. Small exact coefficients

For $\ell\ge3$, let $c_\ell(G)$ denote the number of unoriented simple
cycles of length $\ell$, and $c^\circ_\ell(G)$ the number of induced such
cycles. Write $d_\ell=c_\ell(G)/|V(G)|$ and likewise for induced cycles,
and $k_{23}$ for the number of induced $K_{2,3}$ copies per vertex.

The following local support calculations use Section 2. Since the
relevant degrees are at most 5, they require only all labelled simple
graphs of at most six vertices with maximum degree at most 3 and no
cut vertex. All nonzero support terms are in the following table,
with $j\gamma_j$ used for exact integer entries. The last zero row
is included to show that the only other C4-free case through six
vertices vanishes. A single edge always contributes $-1$ in every
column. For precision, the entries are $j B_j(F)$, not $j\gamma_j(F)$.

| Support graph | j=1 | 2 | 3 | 4 | 5 |
|---|---:|---:|---:|---:|---:|
| C3 |0|-2|-6|-14|-30|
| C4 |0|0|3|12|30|
| C5 |0|0|0|-4|-20|
| K2,3 |0|0|0|4|15|
| C6 |0|0|0|0|5|
| C6 with chord joining distance-2 positions |0|0|0|0|0|

The C4 and K2,3 rows are used only through degree 4 in the
triangle-free expansion. The C3,C5,C6, and zero row are used through
degree 5 in the C4-free expansion. The table can be checked via the
following exact finite algorithm, implemented by local_coefficients.py.
For any labelled graph $F$, set $p_k=[z^k]f_F$ by rank
inclusion-exclusion. The scaled log coefficients are integers determined
by logarithmic differentiation:
$$
 b_k(F)=kp_k-\sum_{j=1}^{k-1}b_j(F)p_{k-j},\qquad b_k=k\gamma_k .
$$
Take the Möbius sum of those integers over all induced subsets. Loop
over every edge bitmask on the required vertex numbers, retain only
subcubic connected cut-vertex-free graphs satisfying the family
condition, and compute this sum. The complete count of retained
labelled supports including the single edge is 26 in the triangle-free
case and 434 in the C4-free case, with the following distribution:
26 = 1 + 3(C4) + 12(C5) + 10(K2,3);
434 = 1 + 1(C3) + 12(C5) + 60(C6) + 360(chorded C6).
For the first family no vertices beyond five are needed; for the second
none beyond six. This is a finite calculation with no isomorphism
oracle or floating-point arithmetic.

It follows, as formal coefficient equalities, that for triangle-free
cubic $G$,
$$
 \psi_G-\tfrac32\log(1-z)
 =d_4 z^3+(3d_4-d_5+k_{23})z^4+O(z^5).
 \tag{2}
$$
All C4 and C5 in this family are induced. For C4-free cubic $G$,
$$
 \psi_G-\tfrac32\log(1-z)
 =-d_3(z^2+2z^3+\tfrac72 z^4+6z^5)
   -d_5(z^4+4z^5)+d_6^\circ z^5+O(z^6).
 \tag{3}
$$
Here every triangle and 5-cycle is induced; a 5-cycle chord would
form a 4-cycle. We retain only induced 6-cycles at degree five.

We also bound the next coefficient in the adverse direction.
For every fixed connected subcubic graph $F$ on $s\ge2$ vertices,
its number of induced copies in an arbitrary subcubic graph of
order $n$ is at most $n3\cdot2^{s-2}/|\operatorname{Aut} F|$.
Indeed bound injective induced embeddings using only a fixed spanning
tree rooted at a leaf: there are $n$ choices of root image, at most 3
for its first neighbor, and at most 2 for each remaining tree edge
when processed from parent to child. Division by the automorphism
number is exact for induced copies. Summing over all labelled graphs
instead of isomorphism classes replaces the weight
$1/|\operatorname{Aut} F|$ by $1/s!$ per labelled graph.

Using the scaled support recurrence above and summing only adverse
signs, we obtain
$$
 \left[z^5\right](\psi_G-\tfrac32\log(1-z))\ge-454/15
 \quad\text{for triangle-free cubic }G,
$$
$$
 \left[z^6\right](\psi_G-\tfrac32\log(1-z))\le76
 \quad\text{for C4-free cubic }G.
$$
The exact evaluation (next_coefficients.py) loops over every labelled
subcubic biconnected graph on up to 6 or 7 vertices respectively.
For clarity, it may enumerate by row-wise edge choices, enforcing
degree between 2 and 3 (all vertices in these supports other than the
already removed edge must have degree at least 2). This does not
exclude any eligible graph. For the P case adverse scaled coefficients
at degree five, grouped by $(s,e,b)$ with multiplicity, are
$(5,5,-20):12$, $(6,7,-5):180$, $(6,8,-5):90$, $(6,9,-20):10$.
For the H case positive scaled coefficients at degree six are
$(6,6,30):60$, $(7,8,6):1260$, $(7,9,12):840$.
Use the weights $|b|3\,2^{s-2}/(j\,s!)$ and sum. These are exactly
the displayed rational bounds. The same induced support recurrence,
now run on the reference graphs, gives nonedge coefficients $-19/5$
at degree five for $P$ and $10$ at degree six for $H$.
Hence
$$
 [z^5](\psi_G-\psi_P)\ge-397/15,\qquad
 [z^6](\psi_H-\psi_G)\ge-66
 \tag{4}
$$
in their respective families.

We continue two more orders in each family by the same exact inclusion-exclusion
and Möbius recurrence, using the equivalent degree-orbit enumeration
in grouped_coefficients.py. This reduces duplicate computation without
omitting any eligible graph. For completeness:
- On $s\ge3$ vertices every connected cut-vertex-free subcubic support
  has all degrees 2 or 3. The number $r$ of degree-3 vertices is even
  by the handshaking lemma.
- For every even $r$, fix degrees 3 on vertices $0,\ldots,r-1$ and 2
  elsewhere. The row-by-row enumeration chooses the subset of later
  neighbors of each vertex of exactly the size needed to attain its
  prescribed degree, rejecting any overfull neighbor. This generates
  every simple graph with the prescribed degrees exactly once.
- Retain those graphs that satisfy the family and biconnectivity
  conditions. For each not already seen, form its full orbit
  under permutations of the two respective degree classes. Count the
  distinct masks in the orbit, and mark all seen. Multiply the orbit
  size by $\binom{s}{r}$ to count graphs with all possible locations
  of the degree-3 vertices. This is exact because the different degree
  assignments are disjoint, equally sized by relabeling, and within a
  fixed assignment the degree-preserving orbits are disjoint.
- The support contribution is invariant under relabeling. Hence for
  the next-order bound one need only compute it for the representative,
  and weight it by the counted number of labeled graphs as above.
  This avoids an unbounded graph search. The same algorithm reproduces
  the earlier full labeled counts and adverse coefficient sums.

The resulting exact adverse coefficient totals and reference coefficients
are given below. "Adverse G" is the bound on the magnitudes of all
negative nonedge coefficients in the P comparison, or all positive
nonedge coefficients in the H comparison, computed as the sum of
$|b|\cdot 3\,2^{s-2}/(j\,s!)$ over eligible labeled supports of adverse sign.
"Reference" is the exact nonedge coefficient of the indicated reference
graph from its induced support enumeration. "Penalty" bounds the
adverse coefficient of the difference of normalized logs; it equals
Adverse G plus Reference for the P comparison, and Adverse G minus
Reference for the H comparison.

| Comparison | Degree j | Adverse G | Reference | Penalty |
|---|---:|---:|---:|---:|
| P |5|454/15|-19/5|397/15|
| P |6|1084/7|-4|1056/7|
| P |7|12104/7|6|12146/7|
| H |6|76|10|66|
| H |7|384|59/2|709/2|
| H |8|4808|149/2|9467/2|

The complete census and nonzero coefficient multiplicities are in
the accompanying grouped replay logs, with support sizes up to 8 for P
and 9 for H. Thus for the respective differences, each additional
listed coefficient is bounded below by minus its penalty. All subsequent
terms are bounded by (1).

## 5. Cycle deficit for the Petersen comparison

It suffices to consider a connected triangle-free cubic $G$ not
isomorphic to $P$. Mark as bad every vertex within graph distance two
of a vertex on a 4-cycle. A radius-two ball has at most ten vertices;
there are at most $40c_4(G)$ bad vertices.

At a good vertex $v$, its radius-two ball consists of a root,
three neighbors, and six distinct depth-two vertices. Distinctness
uses the absence of triangles and of 4-cycles through $v$. Any 5-cycle
through $v$ consists of two root branches and an edge between their
distinct depth-two vertices. There are at most six such edges,
since each depth-two vertex has at most two free incidences.
If equality holds, every leaf expends both incidences within the
leaf layer; the entire ball is a closed component of size ten.
As no 4-cycle vertex lies within distance two of $v$, this component
has girth at least five. It must be the Petersen graph: the six leaves
are in three pairs by common parent; no leaf edges within a pair
(triangle) or two edges from one leaf to a single other pair (4-cycle)
are allowed. Thus between each pair of groups there is a perfect
matching. Up to exchanging labels in each group, two of the three
matchings are fixed and the third must be the remaining choice avoiding
a triangle. This specifies the Petersen graph uniquely.
Since this equality case is excluded, each good vertex lies on at
most five 5-cycles.

At a bad vertex, the count of 5-cycles through it is at most 12:
enumerate the first four edges of an oriented nonbacktracking path,
at most $3\cdot2^3$ choices, with a closing edge forced if present,
then divide by two for orientations. Summing the bounds over all
vertices and dividing by five gives
$$
 c_5(G)/n\le 1+56d_4.
$$
The Petersen graph has twelve 5-cycles, verified e.g. by the same
root-ball description (six per vertex); $c_5(P)/10=6/5$.

Using (2), $k_{23}\ge0$, the adverse coefficients through degree 7,
and the tail (1) with $m=7$, we have
$$
 \psi_G-\psi_P\ge
 d_4 z^3(1-53z)+z^4\left[
 \frac15-\frac{397}{15}z-\frac{1056}{7}z^2-
 \frac{12146}{7}z^3-\frac{2R^8 z^4}{8(1-Rz)}
 \right].
 \tag{5}
$$
For $q=1/z\ge224$, $1-53z>0$. The bracket is strictly positive:
its minimum in that range is at $q=224$, where it is the positive
rational number $209590891295/10260441121308672$ (also checked
in verify_thresholds.py). Thus $\psi_G>\psi_P$, proving strictness.
For a disconnected graph average $\psi_G$ over its connected
components with vertex-count weights, extending the inequality
and characterizing equality.

## 6. Cycle deficit for the Heawood comparison

Take connected cubic $G$ with no 4-cycle, not isomorphic to $H$.
Mark bad vertices within distance three of a vertex on a triangle
or a 5-cycle. A radius-three ball has at most 22 vertices; thus
at most $66 c_3(G)+110 c_5(G)$ vertices are marked.

At a good vertex $v$, the root ball in layers 0,1,2 has sizes
1,3,6. Each of the six leaves has two remaining incidences, all to
vertices at distance 3: a leaf-to-root, wrong-parent or
leaf-to-leaf edge would make respectively a triangle, 4-cycle,
or triangle/5-cycle. For each distance-three endpoint $x$, let $k_x$
count incidences to these leaves. Then $\sum_x k_x=12$, each
$k_x\le3$, and the number of 6-cycles through $v$ is at most
$\sum_x \binom{k_x}{2}\le12$. If equality holds, every attained
$k_x=3$ and there are exactly four endpoints. All degree incidences
of all 14 vertices of this ball are then exhausted internally.
The component has girth at least six and is bipartite, with
color classes of size seven. Its right vertices are triples of
left points; absence of a 4-cycle and the count $7\binom32=\binom72$
show that every pair of points occurs exactly once. This Steiner
triple system on seven points is the Fano plane: select one point,
whose three blocks pair the other six points; the remaining four
triples each choose one from every pair, with each pair of entries
occurring once, specifying the unique order-two Latin square up to
relabeling. The resulting incidence graph is the Heawood graph.
Hence equality is excluded, and every good vertex belongs to at most
eleven 6-cycles.

An arbitrary bad vertex lies on at most $3\cdot2^4/2=24$ 6-cycles,
using the same nonbacktracking path count as before. Summing over
vertices and dividing by six, and noting that induced cycles are
a subset of all cycles, yields
$$
 c_6^\circ(G)/n\le 11/6+143d_3+(715/3)d_5.
$$
The Heawood graph has 28 induced 6-cycles (12 through each vertex),
also following from the point-line incidence construction, so
$c_6^\circ(H)/14=2$.

By (3), the adverse coefficients through degree 8, and the tail (1)
with $m=8$,
$$
 \begin{split}
 \psi_H-\psi_G\ge{}&
 d_3 z^2(1-143z^3)+d_5 z^4(1-(715/3)z)\\
 &+z^5\left[\frac16-66z-\frac{709}{2}z^2-
 \frac{9467}{2}z^3-\frac{2R^9 z^4}{9(1-Rz)}\right].
 \end{split}
 \tag{6}
$$
We have discarded only nonnegative short-cycle coefficients in
deriving this inequality. For $q\ge504$ the two prefactors are
positive and the bracket at $q=504$ equals the positive rational
number $99065882521043/281928702329422848$; it increases with $q$.
This proves the strict connected comparison. Weighted averaging
over components proves the general result.

## 7. Prior work

[1] S. Cambie and J. Jooken, *Counterexamples to conjectures on the
occupancy fraction of graphs*, [arXiv:2311.05542v2](https://arxiv.org/abs/2311.05542v2),
Conjecture 5.2 and Question 5.1; published in Mathematics of Computation 95(360), 2091–2102, [doi:10.1090/mcom/4121](https://doi.org/10.1090/mcom/4121). We address the large-$q$ regime of
both proper-colouring assertions, not their arbitrary-target question.

[2] A. D. Sokal, *Bounds on the Complex Zeros of (Di)Chromatic
Polynomials and Potts-Model Partition Functions*,
[arXiv:cond-mat/9904146](https://arxiv.org/abs/cond-mat/9904146),
Combinatorics, Probability and Computing (2001). Established
chromatic-polymer representation and bounded-degree root bounds.

[3] M. Jenssen, V. Patel and G. Regts, *Improved bounds for the zeros
of the chromatic polynomial via Whitney's Broken Circuit Theorem*,
J. Combin. Theory Ser. B 169 (2024), 233–252.
[doi:10.1016/j.jctb.2024.06.005](https://doi.org/10.1016/j.jctb.2024.06.005).
The framework of rooted trees and ratio induction is standard;
the subcubic auxiliary estimate is supplied self-contained here
and we do not assert it is a new or optimal general root bound.

[4] G. Perarnau and W. Perkins, *Counting independent sets in cubic
graphs of given girth*, JCTB 133 (2018), 211–242.
[arXiv:1611.01474](https://arxiv.org/abs/1611.01474).
Their independent-set results and arbitrary-target Question 2
motivate [1], but are different from proper-colouring minimization
and maximization.

[5] E. Davies, M. Jenssen and W. Perkins, *The upper matching
conjecture for large graphs*, [full text](https://par.nsf.gov/servlets/purl/10330735),
Theorems 7 and 16. Establishes Moore graph extremal canonical
matching and independent-set counts for sufficiently small densities,
using the short-cycle principle. That principle is antecedent;
the present result is specifically a uniform proper-colouring
comparison at large number of colours.

The exact coefficient calculation, quantitative graph-order-uniform
cycle deficit, and tail-bound combination are the stated contribution.
We make no claim to have established the conjectures at small numbers
of colours or to solve all graph homomorphism comparison problems.
