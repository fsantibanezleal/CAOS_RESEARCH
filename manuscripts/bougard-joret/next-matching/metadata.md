# Triangle-free next-matching preprint

## Current version: v0.05 (2026-11-14)

Version DOI [10.5281/zenodo.24232146](https://doi.org/10.5281/zenodo.24232146); concept DOI
[10.5281/zenodo.22343021](https://doi.org/10.5281/zenodo.22343021). The changes of v0.05 are in the history below.

## Previous version: v0.04 (2026-11-04)

Title: The next matching level for triangle-free graphs with bounded degree and an exact Bougard-Joret value.
Version DOI [10.5281/zenodo.23965193](https://doi.org/10.5281/zenodo.23965193); concept DOI
[10.5281/zenodo.22343021](https://doi.org/10.5281/zenodo.22343021). Nine pages, 387,285 bytes, MD5
36b74f1f0a0597676e0153bdff6bbb1a, SHA-256 dff08d59f3c010df2516eb26e963927a2c44525f2aa237415f1aade31b1be9cf;
release tool: 39 gates passed, including a fresh unauthenticated download equal to the frozen file. New in
v0.04: Theorem 8 (f(2d+3,2,d+2) = d^2+4d+2 for every d >= 7) and Theorem 9 (shared neighbourhood), from
EXP-004. The approval record is `publication-gate.json`.

## History (v0.01 record below)

Title: The next matching level for triangle-free graphs with bounded degree.

Author: Felipe Santibanez-Leal, ORCID 0000-0002-0150-3246. Version 0.01, 2026-09-05. License CC BY 4.0. Preprint, not peer reviewed.

Published version DOI: [10.5281/zenodo.22343022](https://doi.org/10.5281/zenodo.22343022). Concept DOI: [10.5281/zenodo.22343021](https://doi.org/10.5281/zenodo.22343021), which resolved to v0.01 at publication and now resolves to v0.05. The v0.01 public record and fresh unauthenticated download were verified: seven pages, 352,871 bytes, MD5 ae0b33876aedff56f7eb17bd0c32ee33, SHA-256 2dbce0d07fcd8b7afab8864cc2cf03d37a753356d395036725b8428ca56b6680.

Evidence at v0.01: CAOS_RESEARCH EXP-003 proof, verdict, source dossier, main certificate and independent NetworkX audit. Main theorem T(d,d+1)=d squared plus d plus two for every d>=7, including T(13,14)=184. BET owns the attaining construction and finite values through degree twelve; this paper supplies the uniform upper bound. Version 0.01 left the related Bougard value within a one-edge bracket. EXP-004 closed that bracket in v0.04; the current v0.05 proves f(2d+3,2,d+2)=d squared plus 4d plus two for every d>=7. The full AEY conjecture remains unresolved.

Two final LaTeX passes; all seven pages visually inspected; no final warnings. Separate proof and manuscript reasoning audits pass. Forty-eight exact saved graphs have independent maximum matching, clique and full vertex-connectivity checks; all 101 repository tests pass. Research PR #255 passed both CI jobs on head b8eb3f6 and merged at 03dc4694beb42184900b238d036dbf5ada84816e. Private mirror PR #613 merged at 74e36ce08fc31d3cb13e983688ed14596cd55b0f. Research, publication and scoped develop integration are complete. The global main release remains separately serialized.

## Version history and next trigger

- v0.01, 2026-09-05: uniform next-matching theorem, fixed-order theorem, strict-interior Bougard bracket and rejected complement shortcut. This is a separate second paper; first-shell v0.02 DOI 10.5281/zenodo.22341644 remains frozen.

Next-version trigger: extend the uniform matching range, classify all attaining graphs, or correct a substantive error. Finite reruns alone do not trigger a version. Published files are immutable; use a new version for changes.
