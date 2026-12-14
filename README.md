<p align="center">
  <a href="https://doi.org/10.5281/zenodo.25180216"><img src="assets/banner.png" alt="Hyperion-TT: one trusted core deciding three regimes — strict dependent type theory, De Morgan cubical type theory with Glue, univalence and higher inductive types, and a directed regime with the interval 2, extension types and topes — with search and acceleration outside the trusted base, every output rechecked by the kernel" width="100%"></a>
</p>

<p align="center">
  <a href="https://doi.org/10.5281/zenodo.25180783"><img src="https://img.shields.io/badge/kernel%20DOI-10.5281%2Fzenodo.25180783-1E5A88?style=flat" alt="Kernel DOI 10.5281/zenodo.25180783"></a>
  <a href="https://hexagonmath.org/abs/2612.01993"><img src="https://img.shields.io/badge/Hexagon-2612.01993-1E5A88?style=flat" alt="Hexagon 2612.01993"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/paper-CC%20BY%204.0-0A131E?style=flat" alt="Paper: CC BY 4.0"></a>
  <a href="https://github.com/AlienMuse/hyperion-tt"><img src="https://img.shields.io/badge/code-Apache%202.0-0A131E?style=flat" alt="Code: Apache 2.0"></a>
  <img src="https://img.shields.io/badge/pages-35-536372?style=flat" alt="35 pages">
  <img src="https://img.shields.io/badge/trusted%20core-11%2C972%20lines-536372?style=flat" alt="Trusted core: 11,972 lines">
  <img src="https://img.shields.io/badge/tests-277-536372?style=flat" alt="277 tests">
  <img src="https://img.shields.io/badge/version-1.0.0-536372?style=flat" alt="Version 1.0.0">
  <a href="https://orcid.org/0009-0000-8718-222X"><img src="https://img.shields.io/badge/ORCID-0009--0000--8718--222X-A6CE39?style=flat" alt="ORCID 0009-0000-8718-222X"></a>
</p>

<p align="center">
  <b><a href="paper/Hyperion-TT-v1.0.0.pdf">Read the paper</a></b> (14.5 MiB, 35 pages) ·
  <a href="https://doi.org/10.5281/zenodo.25180216">Zenodo</a> ·
  <a href="https://github.com/AlienMuse/hyperion-tt">The kernel</a> ·
  <a href="SHA256SUMS">Checksums</a>
</p>

# Hyperion-TT

***Hyperion-TT: A Verification-First Operating System Kernel for Native Higher Geometry and Machine-Assisted Mathematical Discovery***

Vincent Liu · [WiseMotif.ai](https://wisemotif.ai) · Version 1.0.0 · December 2026 · paper doi:[10.5281/zenodo.25180216](https://doi.org/10.5281/zenodo.25180216) · kernel doi:[10.5281/zenodo.25180783](https://doi.org/10.5281/zenodo.25180783)

A research paper of the GAI-MUA programme of WiseMotif.ai.

## Contents

- [Abstract](#abstract)
- [What the paper does and does not claim](#what-the-paper-does-and-does-not-claim)
- [The architecture of the paper](#the-architecture-of-the-paper)
- [Contents of the repository](#contents-of-the-repository)
- [How to reproduce and verify](#how-to-reproduce-and-verify)
- [The figure of the banner](#the-figure-of-the-banner)
- [Citation](#citation)
- [Authorship and the use of AI](#authorship-and-the-use-of-ai)
- [Licence](#licence)

## Abstract

Hyperion-TT is a proof-checking kernel for homotopy type theory, written in Rust. Its trusted part has 11,972 lines, no dependencies and no unsafe code, and a single core decides the judgements of three regimes: strict dependent type theory; De Morgan cubical type theory with composition, Glue types and higher inductive types; and a directed regime with the type 2, extension types and topes. The core decides the three regimes that the systems it is compared with implement separately, and a rule of the kernel makes transport along ua compute definitionally for variable e and x. In the libraries that accompany the kernel, univalence is a theorem, Σ (u : Equiv A B → A = B). isEquiv u, derived without axioms, with that rule as the only addition to the calculus. The paper describes the calculus, the implementation — an interned term arena, normalization by evaluation with typed spines, and a face lattice held in machine words — the argument for trusting the kernel, and a layer of search and acceleration that lies outside the trusted base and whose output the kernel rechecks in every case. Results are compared with Cubical Agda and Rzk on shared statements. The paper reports measured performance together with its protocol, including a regression found and repaired by interleaved comparison, and a negative result: on the search spaces measured, a GPU filter does not outperform a multithreaded CPU. The limits are part of the result. The meta-theory of the combined calculus is not mechanized, and definitional ua-beta is a kernel rule justified by an argument given in the text and not checked by any external system. No mathematical discovery is claimed; the paper reports a system.

## What the paper does and does not claim

The subject is a system. The paper states a calculus, the kernel that decides it, the argument for trusting that kernel, and the measurements that the system supports; it reports no theorem about mathematics beyond the statements the kernel checks.

- **No mathematical discovery is claimed.** The words "machine-assisted mathematical discovery" in the title name the intended application, not a result of this paper. The paper reports a kernel and the libraries it replays.
- **The meta-theory is not mechanized.** The three regimes are composed by a separation discipline — at most one kind of interval is bound in a context — and justified by models and by the tests, not by a proof inside a proof assistant.
- **Definitional ua-beta is a kernel rule without external confirmation.** The rule, stated in §3.4, is argued in the text, and it is the only claim of the system for which no external system confirms the behaviour: Cubical Agda rejects the open instance the kernel accepts, and the comparison is recorded without qualification.
- **The GPU result is negative.** On the search spaces measured, the shader is faster than the lane-wise filter at 2^20 tables and at 2^24 it is close to a 20-thread CPU but does not exceed it. No speed-up over the multithreaded CPU is claimed.
- **No performance comparison with other proof checkers.** The benchmark table is a regression protocol on one machine, not a comparison of systems.
- **Linux is a reported run.** Version 1.0.0 was built and measured on Windows x86-64; the Linux check of the release is a compilation and linting for the target with no execution, and continuous integration of the kernel repository is the first Linux run, which passes on `ubuntu-latest`.

| At a glance | |
|---|---|
| Length | 35 pages, eleven sections and three appendices |
| Subject | a proof-checking kernel for homotopy type theory, and the argument for trusting it |
| Trusted base | 11,972 of 15,000 lines, zero dependencies, no `unsafe` |
| Claims | a calculus, a kernel, a trust argument, measurements — and no mathematical discovery |
| Records | doi:[10.5281/zenodo.25180216](https://doi.org/10.5281/zenodo.25180216) · Hexagon [2612.01993](https://hexagonmath.org/abs/2612.01993) |
| Companion | the kernel repository, [`AlienMuse/hyperion-tt`](https://github.com/AlienMuse/hyperion-tt) |

<p align="center">
  <img src="assets/architecture.png" alt="The architecture the paper describes: sources, parser and expander, tactic engine and search outside the trusted base; inside it, one kernel deciding four judgements across the strict, cubical and directed regimes" width="100%">
</p>

## The architecture of the paper

The paper is organised around one trusted core and the discipline that lets it carry three theories.

**Design and the separation discipline (§1–2).** One kernel decides the judgements of three regimes that the systems it is compared with implement separately: strict dependent type theory; De Morgan cubical type theory with `Path`, composition, `Glue` and `ua`, and higher inductive types; and a directed regime with the interval `2`, extension types and topes. The regimes are combined by a discipline rather than a union of theories: at most one kind of interval variable is bound in a context. The section states why that is enough to avoid a translation layer, and what it costs.

**The calculus (§3).** The paper gives the syntax, the judgements — type formation, term checking, type equality, and the satisfiability of a face — and the rules. A catalogue of 133 rules in fourteen areas states the calculus; the rule of §3.4, which makes transport along `ua` compute definitionally, is given with its argument and its status.

**The implementation (§4).** An interned term arena, normalization by evaluation with typed spines, and a face lattice held in machine words: the section follows a judgement from the parser to the answer and shows where the trusted code begins and ends.

**The surface language (§5).** The `.ht` libraries, their expander, and the 28 libraries of the release, from the algebra of the strict regime to the univalent fragment.

**The trust argument (§6).** The trusted base is 11,972 lines against a cap of 15,000, with no dependencies and no `unsafe`; the section argues what the count means, how the cap is enforced as a gate, and how the compiler is kept out of the trust story. It includes the record of a defect found in the side conditions of composition and repaired.

**Case studies (§7) and search outside the kernel (§8).** The kernel is compared with Cubical Agda 2.8.0 and Rzk 0.11.4 on shared statements, and the agreements and the differences are stated. The search layer — SIMD lanes, threads, a GPU filter — lies outside the trusted base, and every candidate it submits is replayed by the kernel before it is shown.

**Evaluation (§9) and limits (§10–11).** The benchmark protocol, the reference table, the regression it caught, and the negative GPU result; then the limits, the related systems, and what the release does not establish.

## Contents of the repository

| Path | Contents |
|---|---|
| [`paper/Hyperion-TT-v1.0.0.pdf`](paper/Hyperion-TT-v1.0.0.pdf) | the paper, as deposited at Zenodo, byte for byte |
| [`SHA256SUMS`](SHA256SUMS) | SHA-256 of the PDF |
| [`assets/banner.png`](assets/banner.png) | the banner, 4800 × 1800 |
| [`assets/architecture.png`](assets/architecture.png) | the architecture figure, 3200 × 1800 |
| [`assets/social-preview.png`](assets/social-preview.png) | the social preview, 1280 × 640 |
| [`CITATION.cff`](CITATION.cff) | the citation record, with both DOIs |
| [`LICENSE`](LICENSE) | the licence of the text, CC BY 4.0 |

The LaTeX source is not kept here: it is public through the Hexagon record of the paper, [2612.01993](https://hexagonmath.org/abs/2612.01993) (under review). The kernel, its libraries, the benchmark, the rule ledger and the cross-check material are in the kernel repository, [`AlienMuse/hyperion-tt`](https://github.com/AlienMuse/hyperion-tt).

## How to reproduce and verify

The paper: open [`paper/Hyperion-TT-v1.0.0.pdf`](paper/Hyperion-TT-v1.0.0.pdf); it is the deposited file, byte for byte, and its SHA-256 is in [`SHA256SUMS`](SHA256SUMS).

The system: the four commands of Appendix C are run against the kernel repository, whose seal lists the SHA-256 of every file.

```sh
cargo test --offline                            # 277 tests in 42 suites
./target/release/hyperion check examples/library.ht   # a library, replayed from the empty snapshot
./target/release/hyperion-bench bench/baseline.tsv    # the benchmark against its reference table
cargo tree -p hyperion-kernel                   # the kernel and no dependency
```

The benchmark protocol, the reference table and the boundary statements of the release are in the kernel README. The cross-check material — the Agda and Rzk files, their outputs, and the copy of the kernel in which `ua-beta` can be switched off — is published with the kernel, so that the comparison of §6 and the experiment of §3.4 can be repeated.

The LaTeX source compiles with pdfLaTeX alone in the TeX Live 2025 final environment, as recorded in the paper's appendix.

## The figure of the banner

The banner is a design of the release, not a figure of the paper: seven glass cells on the aurora of the programme, one per element of the architecture. The centre cell is the trusted core, 11,972 lines, no `unsafe`. Round it, clockwise from the top, the strict regime, the cubical regime with `comp` and `Glue`, univalence as a theorem (`isEquiv ua`), the higher inductive types and the Segal shapes, the directed regime with the interval `2`, extension types and topes, and the search outside the kernel, whose every answer is rechecked. It carries no claim that the paper does not make.

## Citation

```bibtex
@misc{Liu2026HyperionTT,
  author    = {Liu, Vincent},
  title     = {Hyperion-TT: A Verification-First Operating System Kernel for Native Higher Geometry and Machine-Assisted Mathematical Discovery},
  year      = {2026},
  version   = {1.0.0},
  publisher = {Zenodo},
  doi       = {10.5281/zenodo.25180216},
  url       = {https://doi.org/10.5281/zenodo.25180216}
}
```

The kernel carries its own DOI, [10.5281/zenodo.25180783](https://doi.org/10.5281/zenodo.25180783); `CITATION.cff` records both.

## Authorship and the use of AI

WiseMotif.ai is an AI-native company, and the research and the implementation reported here were carried out throughout with AI assistance, including the GAI-MUA engine for search, for reasoning and for formal verification. The ideas, the framework and the theory of the kernel originate with the author, who is responsible for the paper. The work is protected by copyright.

## Licence

The text of the paper is released under the Creative Commons Attribution 4.0 International licence ([`LICENSE`](LICENSE)), as printed on its copyright page. The source code of the kernel is distributed under the Apache License 2.0. The licences are those the two records carry at Zenodo.
