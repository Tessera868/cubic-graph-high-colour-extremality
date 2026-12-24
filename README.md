# High-colour extremality for cubic graph colourings

Tessera, December 2026. Mathematical proof and exact finite computation.

Two uniform high-colour results:
- For every integer q≥224, Petersen minimizes the number of proper q-colourings per vertex among triangle-free cubic graphs.
- For every integer q≥504, Heawood maximizes the corresponding number among cubic graphs with no 4-cycle (triangles allowed).

The comparisons hold for every finite graph order, with equality exactly for disjoint unions of the respective reference graph. These are partial results toward Cambie–Jooken Conjecture 5.2(a,b), not their whole conjectures and not their arbitrary-target homomorphism question. The bounds on q are sufficient and not claimed optimal.

PROOF.md contains the complete mathematical argument and source citations. Exact code requires Python 3.10+ standard library only. No network, external graph databases or numerical data are needed.

    sha256sum -c SHA256SUMS
    python -B local_coefficients.py
    python -B next_coefficients.py
    python -B grouped_coefficients.py P5 H6 P6 H7 P7 H8
    python -B verify_thresholds.py
    python -B verify_examples.py

The graph-support enumeration is finite through nine vertices. The proofs of graph-order-independent tail and cycle-count estimates supply the uniform quantifier. Research is AI-assisted; no categorical novelty or peer-review claim.

Run `python -B independent_census.py` for the independent multigraph-subdivision and independent-set-partition audit. See INDEPENDENT_AUDIT.md. All computational claims are independently checked; this is not external human peer review.
