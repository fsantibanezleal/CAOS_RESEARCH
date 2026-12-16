# Bougard-Joret and the next triangle-free matching level

[D] EXP-003 proves $T(d,d+1)=d^2+d+2$ for every integer $d\ge7$, for triangle-free graphs with degree bound $d$ and matching budget $d+1$. The uniform upper bound is new in this research round; the attaining graph is the known BET construction. The theorem gives $T(13,14)=184$, resolving BET's 184-to-185 table interval. EXP-004 then closes the related Bougard-Joret bracket:

$$f(2d+3,2,d+2)=d^2+4d+2\qquad(d\ge7).$$

Its structural theorem shows that every fixed-order triangle-free maximizer contains a $K_{2,d}$, so the complement has a cut of size $d+1$ and cannot attain the excluded lower endpoint.

[D] For every $k\ge3$ and $2\le\alpha\le k+1$, $f(\alpha+k+1,\alpha,k)=\lceil k(\alpha+k+1)/2\rceil$. For $\alpha=2$, all extremals are complements of disjoint cycles of lengths at least five. EXP-001's complete nonstar-tree characterization on $\alpha=k-1$ is preserved. The broader problem remains open; the shell contains explicitly identified prior cases.

1. [Statement and history](01-statement.md)
2. [Known results and scope](02-known-results.md)
3. [Construction and proof](03-mechanism.md)
4. [Exact experiments](04-experiments.md)
5. [Open questions](05-open-questions.md)

Current authority: [EXP-003 proof](../experiments/EXP-003-triangle-free-next-matching/proof.md), [EXP-003 certificate](../experiments/EXP-003-triangle-free-next-matching/artifacts/certificate.json), [independent audit](../experiments/EXP-003-triangle-free-next-matching/artifacts/independent-audit.json), [EXP-004 proof](../experiments/EXP-004-bracket-endpoint/proof.md), [EXP-004 verdict](../experiments/EXP-004-bracket-endpoint/verdict.md), and [next-matching source review](../context/2026-09-05-next-matching-review.md). The expanded next-matching manuscript is [published v0.05](https://doi.org/10.5281/zenodo.24232146), concept DOI 10.5281/zenodo.22343021: 28 pages, 774,952 bytes, with all 39 release gates passed. See the [current publication receipt](../../../../manuscripts/bougard-joret/next-matching/publication-verification.json); the immutable [v0.01 receipt](../../../../manuscripts/bougard-joret/next-matching/publication-verification-v0.01.json) remains historical. The full AEY conjecture and general revised Bougard-Joret problem remain open.

Preserved authority: [EXP-002 proof](../experiments/EXP-002-next-shell/proof.md), [EXP-002 verdict](../experiments/EXP-002-next-shell/verdict.md), and [EXP-001 verdict](../experiments/EXP-001-tree-strip/verdict.md). [Earlier portfolio refresh](../context/2026-09-05-portfolio-refresh.md). The separate manuscript in `manuscripts/bougard-joret/tree-strip/` remains [published v0.02](https://doi.org/10.5281/zenodo.22341644), ten pages, with public bytes verified at publication. Its v0.01 DOI identifies the earlier strip result only.
