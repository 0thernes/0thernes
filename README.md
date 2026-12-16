# Alexander Stephen Donahue (`0thernes`)

**Independent Researcher · Spokane, Washington, USA**  
**ORCID:** [`0009-0006-8168-9648`](https://orcid.org/0009-0006-8168-9648) · **Web:** [`0thernes.art`](https://0thernes.art) · **Contact:** `0_0@0thernes.art` · **Master Archive:** [`0thernes/0thernes-research-archive`](https://github.com/0thernes/0thernes-research-archive) ([Live Portal](https://0thernes.github.io/0thernes-research-archive/))

[![ORCID](https://img.shields.io/badge/ORCID-0009--0006--8168--9648-A6CE39.svg)](https://orcid.org/0009-0006-8168-9648)
[![OpenAIRE](https://img.shields.io/badge/OpenAIRE-157%20Indexed%20Products-005596.svg)](https://explore.openaire.eu/search/find/research-outcomes?fv0=Alexander%20Stephen%20Donahue&f0=author)
[![Palomar Registry](https://img.shields.io/badge/Palomar-PALOMAR--2026--12--07--000031-2ea44f.svg)](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-07-000031)
[![Lean 4](https://img.shields.io/badge/Lean%204-Zero--Mathlib%20%7C%20Six--Kernel%20Verified-1f6feb.svg)](https://github.com/0thernes/0thernes-research-archive)
[![Erdős #142](https://img.shields.io/badge/Erd%C5%91s%20%23142-OPEN%20%7C%20Frontier%20Atlas-7057ff.svg)](https://github.com/0thernes/erdos-142-atlas)

Zero-Mathlib **Lean 4** formalizations, multi-kernel machine-checked mathematics, exact rational & SAT/LRAT certificates, and open-problem structural atlases — centered on **Erdős Problem #142** (progression-free sets $r_k(N)$, Behrend constructions, ternary cap sets, finite affine geometry, Sum-of-Squares / Sherali–Adams hierarchies, and formal specification theory), quantum contextuality, Yang–Baxter / self-distributive algebra, and spectral tiling.

> **Honest Scope Notice:** **Erdős Problem #142 remains OPEN.** Every preprint and repository linked below is **not externally peer reviewed** and explicitly discloses AI assistance. Machine-checked Lean 4 theorems (verified with zero `sorry`, zero `admit`, zero custom axioms, and zero `native_decide`), exact integer/rational certificates, and open conjectures are strictly separated in every package.

---

## Live Scholarly Registries & Persistent Identifiers

| Platform | Live Identifier / Index | Verified Live Footprint (2026-12-16) |
|---|---|---|
| **ORCID** | [`0009-0006-8168-9648`](https://orcid.org/0009-0006-8168-9648) | **162 live work groups** indexed on `pub.orcid.org` |
| **OpenAIRE Graph / Explore** | [Author Outcome Index](https://explore.openaire.eu/search/find/research-outcomes?fv0=Alexander%20Stephen%20Donahue&f0=author) | **157 live research products** indexed via OpenAIRE Graph v2 (incl. OmniTitan software DOIs below) |
| **Zenodo / DataCite DOIs** | `10.5281/zenodo.*` | Live HTTP 200 releases incl. [`25226665`](https://doi.org/10.5281/zenodo.25226665), [`25226958`](https://doi.org/10.5281/zenodo.25226958), [`25240338`](https://doi.org/10.5281/zenodo.25240338), [`25242519`](https://doi.org/10.5281/zenodo.25242519), [`25224624`](https://doi.org/10.5281/zenodo.25224624) |
| **Palomar Registry** | [`PALOMAR-2026-12-07-000031`](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-07-000031) | Live `registered` (`trust: high`) entry on `erdos-142-ten-frontiers`; [`PalomarArchive/0thernes--catalytic-register-frontiers--a30e7f0d7a5a`](https://github.com/PalomarArchive/0thernes--catalytic-register-frontiers--a30e7f0d7a5a); plus **4 additional `status: pass` Palomar Mechanical Preflight runs** (`erdos142-mrst-all-prime` + all 3 OmniTitans) |
| **Software Heritage (SWH)** | `swh:1:snp:*` | Permanent cryptographic Git archival across all flagship hubs, releases, and formal proofs |
| **Master Research Archive** | [`0thernes/0thernes-research-archive`](https://github.com/0thernes/0thernes-research-archive) | **126 public entries** (53 Tier I + 17 Tier II + 56 Tier III) · **143 audited results** · **69 pinned submodules** · DigiCert RFC 3161 TSA sealed |

---

## Upstream Benchmark & Formalization Contributions

### Terence Tao's Optimization Constants (`teorth/optimizationproblems`)

| Constant | Status | Bound & Verification Summary | Link |
|---|---|---|---|
| **4a — Ternary Cap-Set Constant** | **Merged (Live on `main`)** | **$C_{4a} > 2.2297163382^*$** (`[Don2026-4a]`, 1D pure-kernel Lean 4.36.0 `2.2297163214` + 2D exact inclusion–exclusion Perron transfer) | [PR `#857`](https://github.com/teorth/optimizationproblems/pull/857) · [`constants/4a.md`](https://github.com/teorth/optimizationproblems/blob/main/constants/4a.md) |
| **4c — Behrend Constant** | **Merged (`[Don2026-4c]`) + Open PR `#928`** | Merged **$C_{4c} < 2.505332615^*$** (`[Don2026-4c]`); open mergeable **PR `#928`** (`[Don2026-4c2]`) improves to **$C_{4c} < 2.505332346^*$** ($C_{\mathrm{nat}} < 2.085825997$, $\lambda = 145{,}129{,}603/250{,}000{,}000$), verified across **6/6 independent Lean 4.35.0 kernels** with zero `Classical.choice` (`24/24` choice-free, `12/12` zero-axiom) and dual exact `Fraction` verifiers | [PR `#928`](https://github.com/teorth/optimizationproblems/pull/928) · [`constants/4c.md`](https://github.com/teorth/optimizationproblems/blob/main/constants/4c.md) · [`erdos-142-behrend-4c-signed-asymmetric`](https://github.com/0thernes/erdos-142-behrend-4c-signed-asymmetric) |

### Google DeepMind Formal Conjectures (`google-deepmind/formal-conjectures`)

| Item | Status | Summary | Link |
|---|---|---|---|
| **PR `#10614`** | **Open · Mergeable · CI Green** | `feat(ErdosProblems/142): add Real.ExpLogExpr Hardy-field AST and anti-trivialization variants` — introduces a finite-depth Hardy-field syntax AST (`Real.ExpLogExpr`) eliminating trivial self-referential witness loopholes (`answer := r`) in `ErdosProblems/142.lean`, paired with companion DOI [`10.5281/zenodo.25240338`](https://doi.org/10.5281/zenodo.25240338) | [PR `#10614`](https://github.com/google-deepmind/formal-conjectures/pull/10614) |
| **Issue `#8740`, PR `#9181`, PR `#8529`** | **Public Contributions** | Statement-fidelity audits, specification boundary documentation, and formalization improvements | [Issue `#8740`](https://github.com/google-deepmind/formal-conjectures/issues/8740) · [PR `#9181`](https://github.com/google-deepmind/formal-conjectures/pull/9181) · [PR `#8529`](https://github.com/google-deepmind/formal-conjectures/pull/8529) |

---

## Erdős Problem #142 — Canonical Hubs & Flagship Formalizations

### Core Navigation Hubs

| Repository | Role | Live Links |
|---|---|---|
| [`0thernes/erdos-142-atlas`](https://github.com/0thernes/erdos-142-atlas) | Master Erdős #142 possibility-space atlas, bound register (`BOUND_ZOO.csv`), findings ledger (`FINDINGS.tsv`), 550+ Lean files, and 22-pillar High-Strangeness ledger | [Live Site](https://0thernes.github.io/erdos-142-atlas/) · [Cross-Registry Index](https://github.com/0thernes/erdos-142-atlas/blob/main/docs/CROSS_REGISTRY_SCHOLARLY_INDEX.md) |
| [`0thernes/erdos-142-frontier-dossier`](https://github.com/0thernes/erdos-142-frontier-dossier) | Companion Lean 4.35.0 proof core, 6-family LRAT SAT proof suite, zero-`unsafe` Rust verifiers, and exact rational `SA_R2` certificates | [Cross-Registry Index](https://github.com/0thernes/erdos-142-frontier-dossier/blob/main/docs/CROSS_REGISTRY_SCHOLARLY_INDEX.md) |
| [`0thernes/erdos-142-state-of-the-frontier`](https://github.com/0thernes/erdos-142-state-of-the-frontier) | Living comparative synthesis (Edition 1.4.0), interactive Atlas & Verification Lab, 30-tier repository review, and offline SHA-256 verification suite | [Interactive Atlas](https://0thernes.github.io/erdos-142-state-of-the-frontier/) · [Verification Lab](https://0thernes.github.io/erdos-142-state-of-the-frontier/Lab.html) |
| [`0thernes/erdos-142-ten-frontiers`](https://github.com/0thernes/erdos-142-ten-frontiers) | Live registered Palomar `high`-trust formalization of four 2026 additive-combinatorics preprints in zero-Mathlib Lean 4.36.0 | [`PALOMAR-2026-12-07-000031`](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-07-000031) |

### Palomar-Preflighted OmniTitan Trio (Zero-Mathlib Lean 4.35.0 · 6-Kernel Verified · Live Zenodo + OpenAIRE + SWH)

| Repository | Result Summary | Zenodo DOI & OpenAIRE | Palomar Mechanical Preflight (`mode: full`) | Software Heritage Snapshot |
|---|---|---|---|---|
| [`erdos-142-all-order-lasserre`](https://github.com/0thernes/erdos-142-all-order-lasserre) | Unconditional all-order Lasserre / SoS linear lower bound $\ge c_{r,k} N$ with full localizing PSD matrices across $\mathbb{Z}/p\mathbb{Z}$, $\{1,\dots,N\}$, and $\mathbb{F}_3^n$ (`con-ron`: 7,392 decls + `nanoda`) | [`10.5281/zenodo.25226665`](https://doi.org/10.5281/zenodo.25226665) · [OpenAIRE](https://explore.openaire.eu/search/software?pid=10.5281%2Fzenodo.25226665) | [PASS (`high`, 0 err, 0 warn)](https://github.com/0thernes/erdos-142-all-order-lasserre/actions/runs/49582177030) @ `1967f52` | `swh:1:snp:27c5a1b8eba28f50d688017fde02c1bbe056a311` |
| [`erdos-142-behrend-4c-multitier`](https://github.com/0thernes/erdos-142-behrend-4c-multitier) | Certified $K=16$ multi-tier signed-displacement torus tower ($C_2 < 2.50533574$, $C_e < 2.08582882$, 272,033-cell zero-float oracle; `con-ron`: 4,307 decls + `nanoda`) | [`10.5281/zenodo.25226958`](https://doi.org/10.5281/zenodo.25226958) · [OpenAIRE](https://explore.openaire.eu/search/software?pid=10.5281%2Fzenodo.25226958) | [PASS (`high`, 0 err)](https://github.com/0thernes/erdos-142-behrend-4c-multitier/actions/runs/49586455822) @ `39947aa` | `swh:1:snp:37bcc4c33c2e69c2d0d55651b8aeabf642f1bcd6` |
| [`erdos-142-gameproof-oscillation`](https://github.com/0thernes/erdos-142-gameproof-oscillation) | Game-proof specification theory, bounded-syntax anti-exploit barrier, and fixed-radix literal-vs-log oscillation dichotomy (`con-ron`: 4,406 decls + `nanoda`) | [`10.5281/zenodo.25240338`](https://doi.org/10.5281/zenodo.25240338) · [OpenAIRE](https://explore.openaire.eu/search/software?pid=10.5281%2Fzenodo.25240338) · Companion to [DeepMind `#10614`](https://github.com/google-deepmind/formal-conjectures/pull/10614) | [PASS (`high`, 0 err)](https://github.com/0thernes/erdos-142-gameproof-oscillation/actions/runs/49586476839) @ `f2b9efb` | `swh:1:snp:572cd255368806f73a580ed38fe0f46fe941e94e` |

### Additional Flagship Erdős #142 Releases

- **[`erdos-142-behrend-4c-signed-asymmetric`](https://github.com/0thernes/erdos-142-behrend-4c-signed-asymmetric)** — Behrend `4c` overall world record **$C_{4c} < 2.505332346$** ($C_{\mathrm{nat}} < 2.085825997$), 6-kernel choice-free Lean 4.35.0 ([Green CI `#49624849051`](https://github.com/0thernes/erdos-142-behrend-4c-signed-asymmetric/actions/runs/49624849051) · SWHID `swh:1:snp:df0ad496...` · [Tao PR `#928`](https://github.com/teorth/optimizationproblems/pull/928)).
- **[`erdos142-mrst-all-prime`](https://github.com/0thernes/erdos142-mrst-all-prime)** — Zero-Mathlib Lean 4.35.0 proof of MRST Conjecture 4.2 ($w_2(p; p+2) = p(p-1)+3$) for all primes $p \ge 29$ plus pure-kernel $p \in \{5, 7\}$ ([Official Palomar `bubblewrap` PASS `#49585909545`](https://github.com/PalomarRegistry/PalomarSubmission/actions/runs/49585909545)).
- **[`erdos142-torus-reducibility-v3`](https://github.com/0thernes/erdos142-torus-reducibility-v3)** — Pure-kernel `NoLine27` ($M(C_3^2 \times C_9) \le 26$) and conditional 3D torus density ceiling $v_3 \le 74/243$ ([DOI `10.5281/zenodo.25242519`](https://doi.org/10.5281/zenodo.25242519)).
- **[`erdos-142-fifty-omni-frontier-discoveries`](https://github.com/0thernes/erdos-142-fifty-omni-frontier-discoveries)** — 50 machine-checked zero-Mathlib Lean 4.35.0 discoveries `D01`–`D50` across six structural pillars ([DOI `10.5281/zenodo.25224624`](https://doi.org/10.5281/zenodo.25224624)).
- **[`erdos-142-uniform-doubling-k`](https://github.com/0thernes/erdos-142-uniform-doubling-k)** & **[`erdos-142-planar-notch-obstruction`](https://github.com/0thernes/erdos-142-planar-notch-obstruction)** — Sharp all-$k$ uniform interval doubling & Cantor packing (`2 - 2/k`), and all-$\beta \in (1/12, 1/8]$ planar notched-domain Lebesgue outer-measure obstruction.
- **High-Strangeness 22-Pillar Frontier Suite** — 22 standalone `v1.0.0` zero-Mathlib Lean 4.35.0 repositories (`366` audited main theorems, `70,457` Rust `nanoda_bin` declarations, `22/22` Green Ubuntu CI, `22/22` DigiCert RFC 3161 `.tsr`, `22/22` permanent SWHIDs): see [`HIGH_STRANGENESS_22_PILLAR_BREAKTHROUGHS_2026-12-15.md`](https://github.com/0thernes/erdos-142-atlas/blob/main/docs/HIGH_STRANGENESS_22_PILLAR_BREAKTHROUGHS_2026-12-15.md).

---

## Verification & Epistemic Integrity Standard

1. **Multi-Kernel Lean 4 Verification:** Core standalone theorems target **zero-Mathlib Lean 4.35.0 / 4.36.0** with zero `sorry`, zero `admit`, zero `native_decide`, zero `bv_decide`, zero custom axioms, explicit `#print axioms` strictly within `[propext, Classical.choice, Quot.sound]` (choice-free `[propext, Quot.sound]` or `[]` wherever constructive), independent checking across `lean`, `leanchecker`, `leanchecker-paranoid`, `con-leche`, `con-ron`, and `nanoda_bin`, plus live negative tamper-rejection tests.
2. **Independent Exact Computation:** Exact integer/rational Python `Fraction`, zero-`unsafe` Rust, C++20/Zig, and independent LRAT/DRAT proof checkers cross-check every numerical bound.
3. **Cryptographic Provenance:** SHA-256 manifests (`CHECKSUMS.sha256`), DigiCert RFC 3161 trusted timestamps (`.tsr`), Zenodo DataCite DOIs, OpenAIRE Graph indexing, and permanent Software Heritage `swh:1:snp:*` snapshots.
4. **Full Portfolio:** Browse all **126 public research entries** and **143 audited results** (including quantum contextuality, Yang–Baxter / self-distributive equational atlases, spectral tiling, and Shannon capacity) in [`0thernes/0thernes-research-archive`](https://github.com/0thernes/0thernes-research-archive) and [`RESULTS.md`](https://github.com/0thernes/0thernes-research-archive/blob/main/RESULTS.md).
