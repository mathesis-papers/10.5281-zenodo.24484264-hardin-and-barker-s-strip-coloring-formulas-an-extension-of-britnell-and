# Hardin and Barker's strip-coloring formulas: an extension of Britnell and Wildon's enumeration

**Authors:** Haobo Ma, Wenlin Zhang

We extend Britnell and Wildon's marked-partition enumeration (2015, Proposition 8.1) to prove Colin Barker's empirical generating function in the FORMULA entry of 11 October 2018 in OEIS A233254, revision 8, for Hardin's normalized six-column arrays at every positive height, by three-color transfer. An ordered-graph normalization formula and an eight-state matrix prove its associated recurrence. The method also proves the neighboring formulas and all empirical row and column recurrences listed in Hardin's table A233256, revision 6, through seven rows or seven columns. The larger fixed-height cases use explicit finite integer-matrix identities.

- PDF: [frozen public file](paper.pdf)
- DOI: [https://doi.org/10.5281/zenodo.24484265](https://doi.org/10.5281/zenodo.24484265)
- Concept DOI: [https://doi.org/10.5281/zenodo.24484264](https://doi.org/10.5281/zenodo.24484264)
- License: CC-BY-4.0
- Version: 2
- Mathesis record: [hardin-barker-six-column-colorings](https://mathesis-omega-research.apps.chrono-ai.fun/papers/hardin-barker-six-column-colorings?version=2)

## How to cite

Haobo Ma, Wenlin Zhang (2026). Hardin and Barker's strip-coloring formulas: an extension of Britnell and Wildon's enumeration. Mathesis, version 2. https://doi.org/10.5281/zenodo.24484265

## Statement progress

| Statement | Formalization status | Source | Verification basis |
|---|---|---|---|
| Theorem (s1) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/81ea1b50693b21a1d6370aa3e18815afe5f96af2/D5/S3/Combinatorics/TraceAvoidingArrays/HardinA233254TriangleStrip.lean) | No public receipt |
| Lemma (s2) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/81ea1b50693b21a1d6370aa3e18815afe5f96af2/D5/S3/Combinatorics/TraceAvoidingArrays/HardinA233254TriangleStrip.lean) | No public receipt |
| Corollary (s3) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/81ea1b50693b21a1d6370aa3e18815afe5f96af2/D5/S3/Combinatorics/TraceAvoidingArrays/HardinA233254TriangleStrip.lean) | No public receipt |
| Corollary (s4) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/81ea1b50693b21a1d6370aa3e18815afe5f96af2/D5/S3/Combinatorics/TraceAvoidingArrays/HardinA233254TriangleStrip.lean) | No public receipt |
| Corollary (s5) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/81ea1b50693b21a1d6370aa3e18815afe5f96af2/D5/S3/Combinatorics/TraceAvoidingArrays/HardinA233254TriangleStrip.lean) | No public receipt |

## Prove a result from this paper

For a ready paper-owned target, read its statement, mathematical value and source in `lean/targets.json`, then the exact proposition in `lean/targets/TARGET_ID/Target.lean`. In GitHub's browser editor, edit `lean/proofs/TARGET_ID/Solution.lean` and optional helpers under `lean/proofs/TARGET_ID/Modules/`, then open one target per pull request. Read the **Mathesis paper proof** check on that revision. This route needs no local Rust or Lean build, NyxID API token or shared-request registration. See [CONTRIBUTING.md](CONTRIBUTING.md) for the proof declaration, optional local setup and other contribution routes.

Mathesis aggregates paper targets and existing shared requests in one task pool and leaderboard, preserving original proof evidence and existing credit eligibility. Original paper authors and proof contributors remain separate; `formalization/nodes.json` retains the projected statement evidence and attribution. If this repository has no ready paper-owned target, follow the target's linked action in the Mathesis task pool.
