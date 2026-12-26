# Project guide

[Profile](https://github.com/0thernes) · [Research archive](https://github.com/0thernes/0thernes-research-archive) · [Result index](https://github.com/0thernes/0thernes-research-archive/blob/main/RESULTS.md) · [ORCID](https://orcid.org/0009-0006-8168-9648)

The five drawings on my profile are small examples you can investigate yourself. Each one leads into a different part of my work. Expand a section for the related projects, or use the [edition guide](./EDITIONS.md) to find an older source.

## 1 · Artificial life

A glider travels across a grid even though each cell only updates from its neighborhood. What else can a set of local rules produce?

- **Follow one creature.** [Asmodensius](https://github.com/0thernes/Asmodensius) pairs [recorded behavior](https://0thernes.github.io/Asmodensius/viewer/) with preregistered tests. The tests measure specific responses. They cannot establish consciousness.
- **Change the implementation.** Compare the [simulation framework](https://github.com/0thernes/ALife-Framework), [native CPU and GPU experiments](https://github.com/0thernes/asmodensius-native) and [creatures running Ruby bytecode](https://github.com/0thernes/yarvpilled).
- **Change the scale.** Explore [cellular development](https://github.com/0thernes/cellulogonic-mecha), [interacting colonies](https://github.com/0thernes/beast-civilization) and the [multiscale observatory](https://github.com/0thernes/omega-triscale-observatory).

[Browse artificial life projects](https://github.com/0thernes?tab=repositories&q=topic%3Aartificial-life)

<details>
<summary>More on artificial organisms and simulation</summary>

- **Alternative engines** · [Autophage](https://github.com/0thernes/autophage) · [Cosmogonic Quantum Mechalogodrom](https://github.com/0thernes/cosmogonic-quantum-mechalogodrom) · [CQM2](https://github.com/0thernes/CQM2) · [Noetic Organism](https://github.com/0thernes/noetic-organism-omega)
- **Cells and signaling** · [Cellular Engine](https://github.com/0thernes/cellular-engine-omega) · [Synaptic bouton model](https://github.com/0thernes/human-synapse-bouton-lab)
- **Interactive experiments** · [Glitchling](https://github.com/0thernes/glitchling-jam) · [Xenophora](https://github.com/0thernes/xenophora) · [Dimension Omega](https://github.com/0thernes/dimension-omega-singularity)
- **Models and background** · [Integer scoring model](https://github.com/0thernes/alife-singularity-omega-package) · [Formal models](https://github.com/0thernes/god-formal-palomar) · [Study of Fraser Price’s work](https://github.com/0thernes/fraser-price-alife-report)

</details>

## 2 · Hardware and computing history

The 40-pin chip is the 6502. Start with the [museum](https://0thernes.github.io/computer-evolution-lab/), zoom in on the [die](https://github.com/0thernes/computer-evolution-lab/blob/main/docs/screenshots/m6502-die-closeup.jpg), then see how the [emulator is tested](https://github.com/0thernes/computer-evolution-lab/blob/main/tools/dormann-6502.mjs).

For a modern comparison, explore the [mobile silicon workbench](https://0thernes.github.io/xiaomi-17t-pro-lab/) and [its source](https://github.com/0thernes/xiaomi-17t-pro-lab). For the software side of the machine, try [FORGE](https://github.com/0thernes/forge-compiler), an educational compiler and stack virtual machine.

<details>
<summary>Systems, languages and developer tools</summary>

- **Computing systems** · [Planaria virtual machine](https://github.com/0thernes/planaria) · [Calculator](https://github.com/0thernes/professional-calculator) · [SecMesh](https://github.com/0thernes/secmesh-pqsi)
- **Tools for building and learning** · [OppenAgent](https://github.com/0thernes/oppen-agent) · [Prompt Architect](https://github.com/0thernes/prompt-architect) · [Algorithm atlas](https://github.com/0thernes/grimoire-algorithms-of-the-arcane)

</details>

## 3 · Quantum contextuality

In the pictured Mermin–Peres square, `XI` means Pauli X on the first qubit and the identity on the second. The operators in each row or column commute. Five products give the identity and the last column gives its negative. Assigning a fixed sign to every cell would make the product of all six signs positive, since each cell appears twice.

- [Pauli Contextuality Lab](https://github.com/0thernes/pauli-contextuality-lab) brings together the spectral, disjoint Mermin and sequential measurement studies. Start here for the work previously spread across the Hoggar and contextuality prototypes.
- [Pauli–Doily Bridge](https://github.com/0thernes/pauli-doily-bridge) connects Pauli operators to finite geometry. [The Atlas](https://github.com/0thernes/pauli-contextuality-atlas) maps the wider research questions.
- [Kochen–Specker Extremal Lab](https://github.com/0thernes/kochen-specker-extremal-lab) studies minimum sizes **inside specified finite ray pools**. The pool is part of the statement.

<details>
<summary>Quantum information and algebra</summary>

- **Magic and stabilizers** · [Weyl obstructions](https://github.com/0thernes/weyl-magic-obstruction-frontier) · [Stabilizer study](https://github.com/0thernes/weyl-magic-stabilizer-frontier) · [Spectral bounds](https://github.com/0thernes/nonlocal-magic-spectral-frontier) · [Clifford and Radon transforms](https://github.com/0thernes/clifford-radon-stabilizers) · [Schur and Clifford theory](https://github.com/0thernes/schur-clifford-frontier)
- **Geometry and designs** · [Phase space](https://github.com/0thernes/quantum-phasespace-rigidity) · [Quantum Latin designs](https://github.com/0thernes/quantum-latin-design-frontier) · [Spectra](https://github.com/0thernes/quantum-latin-spectrum-frontier) · [Perfect tensors](https://github.com/0thernes/ybe-perfect-tensor-atlas)
- **Identities and finite structures** · [Yang–Baxter equations](https://github.com/0thernes/yang-baxter-equational-frontier) · [Shelves and cycloids](https://github.com/0thernes/ybe-shelf-cycloid-atlas) · [Laver tables](https://github.com/0thernes/simplex-laver-frontier) · [Self-distributivity](https://github.com/0thernes/self-distributive-equational-frontier) · [Quandle orbits](https://github.com/0thernes/quandle-orbit-conduit-frontier) · [Circle geometry](https://github.com/0thernes/quadirectional-topological-conduit)

</details>

## 4 · Catalytic computing

Suppose you borrow a bit `b` whose value you don’t know. Read the circuit from left to right. Each filled dot controls a flip of the circled target. With ⊕ denoting XOR, the four steps are

1. Replace `y` with `y ⊕ b`.
2. Replace `b` with `b ⊕ x`.
3. Replace `y` with `y ⊕ b` using the changed bit.
4. Replace `b` with `b ⊕ x` again.

The output is now `y ⊕ x`, and the borrowed bit has its starting value. This toy circuit illustrates the restoration rule. The [register project](https://github.com/0thernes/catalytic-register-frontiers) builds on Vinciguerra’s work on passive register programs.

| To investigate | Open |
| --- | --- |
| Which operations and assumptions are formalized? | [Statement guide](https://github.com/0thernes/catalytic-register-frontiers/blob/main/docs/statement-fidelity.md) |
| How does the model handle four registers? | [Four-register powering](https://github.com/0thernes/catalytic-register-frontiers/blob/main/lean/Catalytic/FourRegisterPowering.lean) |
| What changes for quantum registers? | [Quantum catalytic registers](https://github.com/0thernes/catalytic-register-frontiers/blob/main/lean/Catalytic/QuantumCatalyticRegisters.lean) |
| How do I repeat the checks? | [Replication instructions](https://github.com/0thernes/catalytic-register-frontiers/blob/main/REPLICATION.md) |

<details>
<summary>Related complexity questions</summary>

- **Computational models** · [Classical proof barriers](https://github.com/0thernes/p-vs-np-frontier-lab) · [Coded retrieval models](https://github.com/0thernes/coded-pir-mlwe-complexity-lab)

</details>

## 5 · Arithmetic progressions

The last drawing selects **0, 2, 6, 8, 18, 20, 24, 26**. Write those numbers in base three. Their digits are all 0 or 2. You can check that no three distinct entries are equally spaced. Erdős #142 asks about the growth of the largest progression-free sets as the interval grows. The general asymptotic problem remains open.

| If you want to… | Start here |
| --- | --- |
| Understand the problem and compare approaches | [State of the Frontier](https://github.com/0thernes/erdos-142-state-of-the-frontier) |
| Find a proof, construction or computation | [Atlas](https://github.com/0thernes/erdos-142-atlas) |
| Check the assumptions behind a claim | [Frontier Dossier](https://github.com/0thernes/erdos-142-frontier-dossier) |
| Reproduce a smaller group of formal results | [Ten Frontiers](https://github.com/0thernes/erdos-142-ten-frontiers) |
| Compare catalogue entries or look up an earlier edition | [Current research views](https://0thernes.github.io/erdos-142-atlas/atlas-suite/) · [Edition history](https://0thernes.github.io/erdos142-battlespace-dashboard/history/) |

For related optimization problems, the [comparison page](https://0thernes.github.io/erdos-142-atlas/atlas-suite/isr.html) distinguishes the cap-set, square-difference and Behrend questions. A listed candidate, a finite certificate and a proof of an asymptotic bound have different scopes. Find the [individual research projects](https://github.com/0thernes?tab=repositories&q=topic%3Aerdos-142) and cite the specific paper or release you used.

<details>
<summary>Individual studies and related questions</summary>

- **Ternary cap sets (4a)** · [Lower-bound construction](https://github.com/0thernes/erdos142-capset-4a-lu-v2-record) · [Slice-rank upper bound](https://github.com/0thernes/erdos142-nilpotent-slice-rank-eg)
- **Square differences (4b)** · [Catalogue study](https://github.com/0thernes/erdos142-sarkozy-4b-record) · [Formalization](https://github.com/0thernes/erdos142-sarkozy-4b-lean-palomar)
- **Behrend constructions (4c)** · [Geometric estimates and conditional transfer](https://github.com/0thernes/erdos-142-behrend-4c-record-v3) · [Row-memory approach](https://github.com/0thernes/erdos142-row-memory-behrend-2505332611)
- **Other directions** · [Oscillation](https://github.com/0thernes/erdos-142-gameproof-oscillation) · [Prime thresholds](https://github.com/0thernes/erdos142-mrst-all-prime) · [Cyclotomic lifts](https://github.com/0thernes/erdos-142-multiroot-cyclotomic-lifts) · [Observatory source](https://github.com/0thernes/erdos142-battlespace-dashboard)
- **Separate questions and reconstructions** · [Erdős #3](https://github.com/0thernes/erdos-3-reciprocal-sums) · [Erdős #160](https://github.com/0thernes/erdos-160-three-color-4ap) · [Family 159 audit](https://github.com/0thernes/openai-family159-forensic-audit) · [Unit distances](https://github.com/0thernes/openai-unit-distance-numberfield-reconstruction)

</details>

## More ways in

- **Analysis.** The Dales–Żelazko studies cover [the counterexample audit](https://github.com/0thernes/dales-zelazko-teardown) and [persistent products](https://github.com/0thernes/Dales-Zelazko-Persistent-Products). See [earlier editions](./EDITIONS.md) for the separate exterior tower and spectral studies.
- **Physics.** Try [black-hole ray tracing](https://github.com/0thernes/black-hole-simulation-lab) or [a discrete model of holography](https://github.com/0thernes/ultrametrica).
- **Models and creative code.** Inspect [a small language model](https://github.com/0thernes/neuralese), [tiny diffusion models](https://github.com/0thernes/neuralese-diffusion) or [procedurally generated worlds](https://github.com/0thernes/thingmaker).

<details>
<summary>Further mathematics, physics and creative software</summary>

- **Probability and combinatorics** · [Barker and Hadamard](https://github.com/0thernes/barker-hadamard-frontier) · [Multinomial variation distance](https://github.com/0thernes/multinomial-tv-conjecture) · [Shannon capacity](https://github.com/0thernes/zero-error-torus-frontier) · [Collatz partial results](https://github.com/0thernes/collatz-conjecture)
- **Spectra and tilings** · [Fuglede](https://github.com/0thernes/fuglede-spectral-tiling-frontier) · [Group tilings](https://github.com/0thernes/chiral-group-tiling-frontier) · [State transfer](https://github.com/0thernes/spectral-eclipse-frontier)
- **Mathematical models** · [Sandpiles and Markov numbers](https://github.com/0thernes/apollonian-sandpile-markov) · [Octonions](https://github.com/0thernes/octonionica) · [Cayley–Dickson algebras](https://github.com/0thernes/cayley-dickson-terrace-frontier) · [Knot identities](https://github.com/0thernes/monodromia) · [Hantzsche–Wendt group](https://github.com/0thernes/promislow-fracton-amoeba)
- **Question catalogues** · [Black holes](https://github.com/0thernes/unsolved-black-hole-problems) · [Mathematics](https://github.com/0thernes/unsolved-mathematics) · [Cross-disciplinary atlas](https://github.com/0thernes/unsolved-problems-mega-atlas)
- **Claims and audits** · [HumanLean](https://github.com/0thernes/HumanLean) · [Right2Solve](https://github.com/0thernes/right2solve) · [Counterexamples and checks](https://github.com/0thernes/right2solve-adversarial-chain)
- **Creative projects** · [Art provenance](https://github.com/0thernes/art-provenance-vault) · [Crystal Mountain](https://github.com/0thernes/crystal-mountain-requiem) · [Glidiebirdie](https://github.com/0thernes/glidiebirdie) · [Case map](https://github.com/0thernes/global-map-app) · [Chaos mode](https://github.com/0thernes/tsotchke-chaos)

</details>

## Versions and credit

The [research archive](https://0thernes.github.io/0thernes-research-archive/) tracks papers, identifiers and revisions. The [December 26 technical inventory](https://github.com/0thernes/0thernes/blob/dc93472d526c1ee84256da7586ee33d8fa5973c9/README.md) preserves the earlier project tables, submission links and registry counts as a dated snapshot. I use AI assistance across these projects. Check the original authors, exact version, assumptions and review status before citing a result.
