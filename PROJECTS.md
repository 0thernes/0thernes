# Project guide

[Profile](https://github.com/0thernes) · [Research archive](https://github.com/0thernes/0thernes-research-archive) · [Result index](https://github.com/0thernes/0thernes-research-archive/blob/main/RESULTS.md) · [ORCID](https://orcid.org/0009-0006-8168-9648)

The five drawings on my profile are small examples you can investigate yourself. Each one leads into a different part of my work.

## 1 · Artificial life

A glider travels across a grid even though each cell only updates from its neighborhood. What else can a set of local rules produce?

- **Follow one creature.** [Asmodensius](https://github.com/0thernes/Asmodensius) pairs [recorded behavior](https://0thernes.github.io/Asmodensius/viewer/) with preregistered tests. The tests measure specific responses. They cannot establish consciousness.
- **Change the implementation.** Compare the [simulation framework](https://github.com/0thernes/ALife-Framework), [native CPU and GPU experiments](https://github.com/0thernes/asmodensius-native) and [creatures running Ruby bytecode](https://github.com/0thernes/yarvpilled).
- **Change the scale.** Explore [cellular development](https://github.com/0thernes/cellulogonic-mecha), [interacting colonies](https://github.com/0thernes/beast-civilization) and the [multiscale observatory](https://github.com/0thernes/omega-triscale-observatory).

[Browse artificial life projects](https://github.com/0thernes?tab=repositories&q=topic%3Aartificial-life)

## 2 · Hardware and computing history

The 40-pin chip is the 6502. Start with the [museum](https://0thernes.github.io/computer-evolution-lab/), zoom in on the [die](https://github.com/0thernes/computer-evolution-lab/blob/main/docs/screenshots/m6502-die-closeup.jpg), then see how the [emulator is tested](https://github.com/0thernes/computer-evolution-lab/blob/main/tools/dormann-6502.mjs).

For a modern comparison, explore the [mobile silicon workbench](https://0thernes.github.io/xiaomi-17t-pro-lab/) and [its source](https://github.com/0thernes/xiaomi-17t-pro-lab). For the software side of the machine, try [FORGE](https://github.com/0thernes/forge-compiler), an educational compiler and stack virtual machine.

## 3 · Quantum contextuality

In the pictured Mermin–Peres square, `XI` means Pauli X on the first qubit and the identity on the second. The operators in each row or column commute. Five products give the identity and the last column gives its negative. Assigning a fixed sign to every cell would make the product of all six signs positive, since each cell appears twice.

- [Pauli Contextuality Lab](https://github.com/0thernes/pauli-contextuality-lab) brings together the spectral, disjoint Mermin and sequential measurement studies. Start here for the work previously spread across the Hoggar and contextuality prototypes.
- [Pauli–Doily Bridge](https://github.com/0thernes/pauli-doily-bridge) connects Pauli operators to finite geometry. [The Atlas](https://github.com/0thernes/pauli-contextuality-atlas) maps the wider research questions.
- [Kochen–Specker Extremal Lab](https://github.com/0thernes/kochen-specker-extremal-lab) studies minimum sizes **inside specified finite ray pools**. The pool is part of the statement.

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

## More ways in

- **Analysis.** The Dales–Żelazko studies center on [the teardown and kernel replay](https://github.com/0thernes/dales-zelazko-teardown) and [persistent products](https://github.com/0thernes/Dales-Zelazko-Persistent-Products) (earlier archived snapshots: [exterior tower](https://github.com/0thernes/dales-zelazko-exterior-tower), [spectral lab](https://github.com/0thernes/dales-zelazko-spectral-lab)).
- **Physics.** Try [black-hole ray tracing](https://github.com/0thernes/black-hole-simulation-lab) or [a discrete model of holography](https://github.com/0thernes/ultrametrica).
- **Models and creative code.** Inspect [a small language model](https://github.com/0thernes/neuralese), [tiny diffusion models](https://github.com/0thernes/neuralese-diffusion) or [procedurally generated worlds](https://github.com/0thernes/thingmaker).

The [research archive](https://0thernes.github.io/0thernes-research-archive/) tracks papers, identifiers and revisions. I use AI assistance across these projects. Check the original authors, exact version, assumptions and review status before citing a result.
