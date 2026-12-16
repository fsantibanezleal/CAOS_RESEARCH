# Bougard-Joret: session handoff

Updated: 2026-12-16.

2026-11-14 state, second line (n > k alpha):
- [MV] All 53 open-window triples with n <= 24 equal t(n,alpha) + ceil(k alpha/2) (EXP-005 to EXP-010). For seven
  pairs (alpha,k) = (3,3), (4,3), (5,3), (3,4), (4,4), (3,5), (3,6) the window ends by order 24, so the second line
  holds for every n there (Bougard-Joret Proposition 8 above the window).
- [V] statements: Didin (Zenodo 10.5281/zenodo.22831382, under review) claims the lower bound of the second line for
  every n > k alpha; not audited here (`context/references.md`).
- [MV] EXP-011: every extremal graph at 35 triples; 40 of them have no partition into alpha cliques, all at k = 3
  with alpha odd; conditional on Didin's Theorem 3 they can occur only there with n <= 4 alpha - 1, or at six small
  triples.
- [D] EXP-013: for every odd alpha and 3 alpha < n <= 4 alpha - 1, alpha - 2 cliques plus a block X6 or X7 on a
  3-edge-connected cubic quotient give a 3-connected graph with the conjectured size, independence number alpha
  and clique cover number alpha + 1; extremal at (22..24,7,3), and everywhere if Didin's Theorem 9 holds.
- [MV] EXP-012: the search pipeline validated at the production parameters (Gates A to F).
- Done 2026-11-14: second-regime v0.03 published (10.5281/zenodo.24229265): order 24, validation, the extremal graphs at 35 triples and the odd-alpha construction. Next: BJB-026 (are X6 and X7 the only blocks; is case (b) realised beyond (10,3,3)).

2026-10-30: portfolio review ([program/portfolio-review-2026-10-30.md](../portfolio-review-2026-10-30.md)): rank 4; first action BJB-014, then exact small-triple data in the second regime n > k*alpha (BJB-016).

2026-12-16 publication reconciliation: no mathematical or publication process is running. The next-matching concept DOI resolves publicly to v0.05, DOI 10.5281/zenodo.24232146. Zenodo's live record and latest-version API agree on record id, version, title, 774,952-byte file and MD5. The local frozen PDF matches the release-gate SHA-256. A fresh byte download recheck was blocked by Zenodo's unusual-traffic filter; the 2026-11-14 release gate and immutable earlier receipts remain preserved.

## 1. State in one screen

[D] EXP-003 proves $T(d,d+1)=d^2+d+2$ for every integer $d\ge7$, where $T$ is the maximum triangle-free edge count under degree and matching bounds. The fixed-order bound at $2d+3$ is also sharp. The new contribution is the uniform upper bound; the attaining BET construction and finite values through $d=12$ are prior work. In particular, $T(13,14)=184$, closing BET's 184-to-185 interval. The full AEY conjecture remains open.

[D] EXP-004 closes EXP-003's one-edge bracket: $f(2d+3,2,d+2)=d^2+4d+2$ for every $d\ge7$. Every fixed-order triangle-free maximizer has two vertices with the same $d$ neighbours, so its complement has a cut of size $d+1$ and cannot attain the excluded lower endpoint. The exact value exceeds the degree-sum prediction by $\lfloor d/2\rfloor-1$.

[MV] EXP-003 certificates PASS: 48 graphs over $d=7,\ldots,30$, 24 rejected raw-complement cuts, and no survivors among 287,564 five-type candidates. The separate NetworkX audit checks all 48 matching numbers, complement independence numbers, and complement connectivities. EXP-004's proof and configuration-split corroboration passed an independent audit. The current next-matching manuscript is v0.05 at DOI 10.5281/zenodo.24232146; v0.01 remains frozen at DOI 10.5281/zenodo.22343022.

[D] EXP-002 extends the result to the full first interior shell: for every $k\ge3$, $2\le\alpha\le k+1$, $f(\alpha+k+1,\alpha,k)=\lceil k(\alpha+k+1)/2\rceil$. For $\alpha=2$, every extremal graph is the complement of disjoint cycles of lengths at least five. The proof owns these universal statements; the experiment verdict owns final audit status. General shell extremizers are not classified beyond this case and the original tree strip.

[MV] EXP-002 certificate PASS: 75 graphs, 45 independent direct checks, 36 Harary cases, 15 odd-degree-sum cases, 75 damaged-edge controls, eight complement-cycle controls, and the complete order-six census of 32,768 graphs with 60 extremals.

[D] EXP-001 proves $f(2k,k-1,k)=k^2$ for every $k\ge3$. Every extremal graph is built from a nonstar tree $T$ on $k+1$ vertices and an independent $(k-1)$-set partitioned into fibers $|S_t|=\deg_T(t)-1$; each fiber misses only its indexing tree vertex. The numerical extension starts at $k=4$; $k=3$ was known. The full Bougard-Joret problem is not solved.

[MV] 86 nonstar tree controls passed; six stars rejected; independent cut/flow and independence checks agree; all 32,768 labeled order-six graphs audited. See the EXP-001 verdict and certificate for exact counts.

## 2. The objects table

| Object | Definition / authority |
|---|---|
| $f(n,\alpha,k)$ | Minimum edges of a $k$-connected graph with order $n$ and independence $\alpha$ |
| $T$ | Nonstar tree of order $k+1$, EXP-001 |
| $S_t$ | Missing-neighbor fiber, cardinality $\deg_T(t)-1$ |
| $G(T,(S_t))$ | Tree plus all cross edges except the fiber nonedges |
| Certificate | EXP-001 `artifacts/certificate.json`, exact finite controls |
| First interior shell | $n=\alpha+k+1$, $k\ge3$, $2\le\alpha\le k+1$; EXP-002 proof |
| Shell certificate | EXP-002 `artifacts/certificate.json`; finite PASS is not a universal proof |
| $T(d,m)$ | Maximum edges of a triangle-free graph with $\Delta\le d$, $\nu\le m$; distinct from Bougard-Joret $f$ |
| Next matching level | $T(d,d+1)=d^2+d+2$, all $d\ge7$; EXP-003 proof |
| $Q_d$ | Known BET attaining graph; its complement has connectivity $d+1$ |
| Bougard exact value | $f(2d+3,2,d+2)=d^2+4d+2$, all $d\ge7$; EXP-004 proof and audit |
| Matching certificate | EXP-003 certificate and separate NetworkX receipt; finite checks support the proof |

## 3. Experiment index

| Experiment | Question | Verdict | Load-bearing result |
|---|---|---|---|
| EXP-001-tree-strip | Adjacent diagonal value and all extremals | CONFIRMED | Uniform proof plus independently checked finite constructions |
| EXP-002-next-shell | Full first-shell value; all alpha-two extremals | CONFIRMED | Complete proof audited; independent exact certificates pass |
| EXP-003-triangle-free-next-matching | Exact next matching level for every $d\ge7$ | Proof and independent audits PASS; published | Uniform upper bound; known BET construction; current manuscript v0.05 DOI 10.5281/zenodo.24232146 |
| EXP-005-second-regime-small | Exact $f$ at the smallest open second-regime triples | CONFIRMED [MV] | Second line of Conjecture 1 holds at all seven: (10,3,3)=17, (11,3,3)=20, (13,4,3)=21, (14,4,3)=24, (15,4,3)=27, (13,3,4)=28, (14,3,4)=32; complete geng enumeration with an exact filter |
| EXP-006-second-regime-beyond-15 | (16,5,3), (17,5,3), (17,4,4), (16,3,5) | CONFIRMED [MV] | 26, 29, 36, 43; independence-pruned generator and early-stopping filter, both gated |
| EXP-007-open-window-to-22 | Every open second-regime triple with n <= 22 | CONFIRMED [MV] | all 28 remaining triples equal the formula; with EXP-005/006, all 39 |
| EXP-008-order-23 | Every open second-regime triple of order 23 | CONFIRMED [MV] | all 8 equal the formula; with EXP-005 to EXP-007, all 47 open triples with n <= 23 |
| EXP-009-order-24 | Every open second-regime triple of order 24 | 4 CONFIRMED, 2 OPEN [MV] | (24,5,3)=54, (24,6,3)=45, (24,5,4)=56, (24,4,5)=70; (24,7,3) >= 40, (24,3,7) >= 94 at the cap |
| EXP-010-order-24-close | The two order-24 edge counts left at the cap | CONFIRMED [MV] | f(24,7,3) = 41, f(24,3,7) = 95; all 53 open triples with n <= 24 hold |
| EXP-011-extremal-structure | Structure of every extremal graph at c (35 triples) | prediction REFUTED (clique partition), Didin-derived predictions hold [MV] | 40 graphs with theta = alpha + 1 at k = 3, alpha odd; s(G) computed exactly |
| EXP-012-pipeline-validation | Pipeline at the production parameters | CONFIRMED [MV] | binaries byte-identical; 0 disagreements in Gates A to E |
| EXP-013-odd-alpha-construction | Extremal graphs without a clique partition for odd alpha | CONFIRMED [MV], proved [D] | X6/X7 construction for every odd alpha |
| EXP-004-bracket-endpoint | Endpoint of $d^2+4d+1\le f(2d+3,2,d+2)\le d^2+4d+2$ | CONFIRMED; independent audit PASS | $f(2d+3,2,d+2)=d^2+4d+2$, $d\ge7$; shared-neighbourhood theorem; configuration SAT d=7 (8/8 UNSAT), d=8 (7/8, eighth excluded by $a+b=2$); next-matching v0.04 10.5281/zenodo.23965193 |

## 4. In flight

2026-11-07: EXP-006 and EXP-007 CONFIRMED (BJB-017): the second line of Bougard-Joret Conjecture 1 holds at all 39 triples of the open window with n <= 22. Nothing running. Next: n = 23 and beyond (BJB-018), and the general second line. Note `second-regime` v0.01 published at 10.5281/zenodo.24044538.

2026-11-06: EXP-005 CONFIRMED (BJB-016): Bougard-Joret's second-regime value holds at the seven smallest triples outside their proved range, by complete enumeration of all candidate graphs. The proved range is floor(n/alpha) >= ceil(k*alpha/2) - alpha + 2 (their Proposition 8). Next open triples need n >= 16.

2026-11-04: EXP-004 CONFIRMED (BJB-014 closed): $f(2d+3,2,d+2)=d^2+4d+2$ for every $d\ge7$. Every triangle-free graph on $2d+3$ vertices with $\Delta\le d$ and $d^2+d+2$ edges has two vertices with the same $d$ neighbours, so its complement is not $(d+2)$-connected. Hypothesis and proof frozen at 29a8840c before computation; independent Opus audit PASS (CAOS_MANAGE `wip/caos-research/bj-exp004-proof-audit-2026-11-04.md`). Next-matching v0.04 published at 10.5281/zenodo.23965193 (39 release gates). Next: BJB-016 (exact small-triple data in the second regime $n>k\alpha$).

Historical September 5 round: EXP-003's committed preflight is `f3fdda6`; its proof and independent audits passed. Version 0.01 was published at DOI 10.5281/zenodo.22343022 and was then concept-latest. Research PR #255 and private mirror PR #613 completed that scoped integration. EXP-004 subsequently closed the bracket, and the current expanded paper is v0.05 at DOI 10.5281/zenodo.24232146. The current receipt is `manuscripts/bougard-joret/next-matching/publication-verification.json`; the v0.01 receipt is preserved separately.

Previous completed round: manuscript v0.02 is PUBLISHED at version DOI [10.5281/zenodo.22341644](https://doi.org/10.5281/zenodo.22341644), concept DOI 10.5281/zenodo.22315251. All 343,535 bytes matched a fresh unauthenticated download at publication; SHA-256 `faed3c5a760390a89bc77945e99837c85a55b09f6923570dcde50f289439d4b7`. API latest-version check and all ten PDF pages passed. After incorporating concurrent develop changes, all 100 repository tests passed. Research PR #251 passed current-head CI and merged at `8055fec`; private mirror PR #611 merged at `a6d642fd`. That research/publication round is complete, and its manuscript is preserved.

The paragraph below records the completed September 4 baseline.

Manuscript v0.01 remains frozen at version DOI `10.5281/zenodo.22315252`. At its publication, a fresh download matched all 319,548 PDF bytes, SHA-256 `a804014fddf8d47ae0dc3988c7b1e6a0d3619daf0a423b398724321095bbb323`, and the API confirmed it was then concept-latest. Research PR #248 merged to develop at `2507925`, and management PR #608 merged at `f09d60ee`. No serialized global release is claimed by this round.

## 5. Next actions

1. Read the EXP-003 and EXP-004 proofs, verdicts and audits before changing the next-matching paper; finite artifacts support but do not replace either proof.
2. Preserve current next-matching v0.05 (DOI 10.5281/zenodo.24232146), its release gate and receipt. Preserve each historical version receipt rather than relabeling an old version as current.
3. The selected next-matching level and its exact Bougard consequence are complete. Future work may address other AEY matching levels, classification of all fixed-order maximizers, other shell extremizers or $n=\alpha+k+2$.
4. The second-regime programme is recorded separately in EXP-005 through EXP-014 and the `second-regime` manuscript. Do not infer a general theorem from the finite order-24 window without the stated Didin conditional input.
5. Require a new committed hypothesis before new computation. No global release or active mathematical process is pending from this handoff.

## 6. Where everything lives

- Operational state: `program/bougard-joret/`.
- Sources and portfolio audit: `problems/combinatorics/bougard-joret/context/`.
- Proof, code and certificate: `problems/combinatorics/bougard-joret/experiments/EXP-001-tree-strip/`.
- Full-shell proof, code and certificate: `problems/combinatorics/bougard-joret/experiments/EXP-002-next-shell/`.
- Next-matching proof and certificates: `problems/combinatorics/bougard-joret/experiments/EXP-003-triangle-free-next-matching/`.
- Narrative: `problems/combinatorics/bougard-joret/wiki/`.
- Preserved published manuscript: `manuscripts/bougard-joret/tree-strip/`, v0.02.
- Published next-matching manuscript: `manuscripts/bougard-joret/next-matching/`, current v0.05 DOI 10.5281/zenodo.24232146, concept DOI 10.5281/zenodo.22343021; v0.01 DOI 10.5281/zenodo.22343022 remains historical.
- Published note: `manuscripts/bougard-joret/second-regime/`, v0.04 (2026-11-14), DOI 10.5281/zenodo.24231735 (adds the characterisation of the extremal graphs without a clique partition, conditional on Didin's Theorem 3); v0.03 (2026-11-14), DOI 10.5281/zenodo.24229265 (order 24, validation, extremal graphs, odd-alpha construction); v0.02 (2026-11-08), DOI 10.5281/zenodo.24059677 (all 47 open triples with n <= 23); v0.01 (2026-11-07), DOI 10.5281/zenodo.24044538, concept 10.5281/zenodo.24044537: EXP-005 to EXP-007, all 39 open second-regime triples with n <= 22.
- Private mirror: `plans/caos-research/bougard-joret/` in the management repository.

## 7. Gotchas

- $T(d,m)$ is a maximum under degree/matching constraints; $f(n,\alpha,k)$ is a minimum under independence/connectivity constraints. Keep them distinct.
- BET owns the attaining construction and known finite values. The new claim is the uniform upper bound, with $T(13,14)=184$.
- Complementing the BET matching extremizer yields connectivity $d+1$, not the required $d+2$. EXP-004 proves every fixed-order maximizer has the same obstruction and therefore selects the upper endpoint exactly.
- The $d=6$ five-cycle blowup has 45 edges, not the formula's 44; it is deliberately outside the theorem range.
- Exactly two surviving tree vertices require the double-star case; the shared-neighbor argument alone is incomplete.
- Nonstar is necessary: a star yields independence number $k$.
- Tree representations do not automatically count unmarked isomorphism classes.
- The local finite controls do not establish the universal quantifier; the written proof does.
- Existing worktrees and management media edits were preserved. Shared releases remain serialized; no global bake or version bump belongs to this problem round.

Lenses ledger: degree sum and residual cyclomatic number yield the tree strip; missing-neighbor fibers and cyclic gaps yield the first shell; shortest-odd-cycle deficits and five neighborhood types yield the next matching upper bound; Tutte-Berge controls arbitrary order; adversarial complement cuts limit the Bougard translation.
