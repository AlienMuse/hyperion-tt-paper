<p align="center">
  <a href="https://doi.org/10.5281/zenodo.25180216"><img src="assets/banner.png" alt="Hyperion-TT：一个可信核判定三种 regime——严格依赖类型论；含 Glue、单价性与高阶归纳类型的 De Morgan 立方类型论；以及带区间 2、扩展类型与 tope 的有向 regime——搜索与加速在可信基之外，每个答案都由内核重检" width="100%"></a>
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
  <b><a href="paper/Hyperion-TT-v1.0.0.pdf">阅读论文</a></b>（14.5 MiB，35 页） ·
  <a href="https://doi.org/10.5281/zenodo.25180216">Zenodo</a> ·
  <a href="https://github.com/AlienMuse/hyperion-tt">内核仓库</a> ·
  <a href="SHA256SUMS">校验和</a>
</p>

# Hyperion-TT

***Hyperion-TT: A Verification-First Operating System Kernel for Native Higher Geometry and Machine-Assisted Mathematical Discovery***

Vincent Liu · [WiseMotif.ai](https://wisemotif.ai) · 版本 1.0.0 · 2026 年 12 月 · 论文 doi:[10.5281/zenodo.25180216](https://doi.org/10.5281/zenodo.25180216) · 内核 doi:[10.5281/zenodo.25180783](https://doi.org/10.5281/zenodo.25180783)

WiseMotif.ai GAI-MUA 纲领的研究论文。

## 目录

- [摘要](#摘要)
- [论文声称什么、不声称什么](#论文声称什么不声称什么)
- [论文的结构](#论文的结构)
- [仓库内容](#仓库内容)
- [如何复现与验证](#如何复现与验证)
- [横幅的图](#横幅的图)
- [引用](#引用)
- [作者与 AI 的使用](#作者与-ai-的使用)
- [许可](#许可)

## 摘要

Hyperion-TT 是用 Rust 写的同伦类型论证明检查内核。可信部分 11,972 行，零依赖，无 `unsafe`；单一内核判定三种 regime 的判断：严格依赖类型论；含复合、Glue 类型与高阶归纳类型的 De Morgan 立方类型论；以及带区间 2、扩展类型与 tope 的有向 regime。所比较的系统各自实现这三种理论，本内核用一个核判定它们，并以一条规则使沿 `ua` 的传输按定义计算。在随内核发布的库里，单价性是定理，Σ (u : Equiv A B → A = B). isEquiv u 无公理导出，该规则是演算中唯一的增补。论文描述演算、实现（驻留式项 arena、带类型化脊柱的按值归一化、以机器字保存的面格）、信任内核的论证，以及可信基之外的搜索与加速层——其每个输出都由内核重检。结果在共享陈述上与 Cubical Agda 和 Rzk 比较。论文报告实测性能及其协议，包括交错比较发现并修复的一次回归，以及一个负结果：在所测搜索空间上，GPU 过滤没有超过多线程 CPU。边界是结果的一部分：组合演算的元理论未机械化，按定义的 ua-beta 是内核规则，由正文给出论证，没有外部系统检过。不声称任何数学发现；论文报告的是一个系统。

## 论文声称什么、不声称什么

主题是一个系统。论文给出演算、判定它的内核、信任该内核的论证，以及系统支持的测量；除内核检过的陈述之外，不报告关于数学的定理。

- **不声称数学发现。** 标题里的 “machine-assisted mathematical discovery” 指预期的应用，不是本论文的结果。论文报告的是一个内核及它重放的库。
- **元理论未机械化。** 三种 regime 由分离纪律组合——一个上下文至多绑定一种区间——靠模型与测试论证，而不是靠证明助手中的证明。
- **按定义的 ua-beta 是内核规则，没有外部系统确认。** 该规则在 §3.4 陈述，在正文中论证；它是系统唯一没有外部确认的声称：Cubical Agda 拒绝内核接受的开放实例，比较记录如实保留。
- **GPU 是负结果。** 在 2^20 表上着色器快于逐通道过滤，在 2^24 上接近 20 线程 CPU 但不超过。不声称对多线程 CPU 的加速。
- **不做与其他证明检查器的性能比较。** 基准表是一台机器上的回归协议，不是系统比较。
- **Linux 是报告过的运行。** 1.0.0 在 Windows x86-64 上构建与测量；发布版的 Linux 检查只是为该目标编译与 lint，没有执行；内核仓库的持续集成是第一次 Linux 运行，在 `ubuntu-latest` 上通过。

| 一览 | |
|---|---|
| 篇幅 | 35 页，十一节与三个附录 |
| 主题 | 面向同伦类型论的证明检查内核，以及信任它的论证 |
| 可信基 | 15,000 行中的 11,972 行，零依赖，无 `unsafe` |
| 声称 | 一个演算、一个内核、一个信任论证、测量——以及不声称任何数学发现 |
| 记录 | doi:[10.5281/zenodo.25180216](https://doi.org/10.5281/zenodo.25180216) · Hexagon [2612.01993](https://hexagonmath.org/abs/2612.01993) |
| 配套 | 内核仓库 [`AlienMuse/hyperion-tt`](https://github.com/AlienMuse/hyperion-tt) |

<p align="center">
  <img src="assets/architecture.png" alt="论文所描述的架构：源码、解析与展开、tactic 引擎与搜索在可信基之外；可信基之内，一个内核在严格、立方与定向三个 regime 上判定四条判断" width="100%">
</p>

## 论文的结构

论文围绕一个可信核与使它能承载三种理论的纪律组织。

**设计与分离纪律（§1–2）。** 一个内核判定三种 regime 的判断：严格依赖类型论；含 `Path`、复合、`Glue` 与 `ua` 以及高阶归纳类型的 De Morgan 立方类型论；以及带区间 `2`、扩展类型与 tope 的有向 regime。三种 regime 由纪律而非理论之并组合：一个上下文至多绑定一种区间变量。该节说明为何这足以避免翻译层，以及代价是什么。

**演算（§3）。** 给出语法、判断——类型形成、项检查、类型相等、面的可满足性——与规则。演算由十四个领域的 133 条规则目录陈述；§3.4 那条使沿 `ua` 的传输按定义计算的规则，连同其论证与状态一并给出。

**实现（§4）。** 驻留项 arena、带类型脊柱的按值归一化、以机器字保存的面格：该节跟随一个判断从解析器到答案，指出可信代码在哪里开始、在哪里结束。

**表层语言（§5）。** `.ht` 库、它们的展开器，以及发布版的 28 个库，从严格 regime 的代数到单价片段。

**信任论证（§6）。** 可信基 11,972 行，上限 15,000，零依赖，无 `unsafe`；该节论证计数意味着什么、上限如何作为门禁执行、编译器如何被排除在信任之外，并记录一次在复合前提条件中发现并修复的缺陷。

**案例研究（§7）与内核之外的搜索（§8）。** 内核在共享陈述上与 Cubical Agda 2.8.0 及 Rzk 0.11.4 比较，一致处与差异处如实陈述。搜索层——SIMD 通道、线程、GPU 过滤——在可信基之外，它提交的每个候选在展示前都由内核重放。

**评估（§9）与局限（§10–11）。** 基准协议、参考表、它抓到的一次回归、GPU 负结果；然后是局限、相关工作，以及发布版没有确立的东西。

## 仓库内容

| 路径 | 内容 |
|---|---|
| [`paper/Hyperion-TT-v1.0.0.pdf`](paper/Hyperion-TT-v1.0.0.pdf) | 论文，与 Zenodo 存缴件逐字节相同 |
| [`SHA256SUMS`](SHA256SUMS) | PDF 的 SHA-256 |
| [`assets/banner.png`](assets/banner.png) | 横幅，4800 × 1800 |
| [`assets/architecture.png`](assets/architecture.png) | 架构图，3200 × 1800 |
| [`assets/social-preview.png`](assets/social-preview.png) | 社交预览图，1280 × 640 |
| [`CITATION.cff`](CITATION.cff) | 引用记录，含两个 DOI |
| [`LICENSE`](LICENSE) | 正文的许可，CC BY 4.0 |

LaTeX 源码不放在这里：它随论文的 Hexagon 记录公开，[2612.01993](https://hexagonmath.org/abs/2612.01993)（审稿中）。内核、它的库、基准、规则账本与交叉核对材料在内核仓库 [`AlienMuse/hyperion-tt`](https://github.com/AlienMuse/hyperion-tt)。

## 如何复现与验证

论文：打开 [`paper/Hyperion-TT-v1.0.0.pdf`](paper/Hyperion-TT-v1.0.0.pdf)；它是存缴件，逐字节相同，SHA-256 在 [`SHA256SUMS`](SHA256SUMS)。

系统：附录 C 的四条命令在内核仓库上运行，该仓库的封印列出每个文件的 SHA-256。

```sh
cargo test --offline                            # 42 个测试套件、277 个测试
./target/release/hyperion check examples/library.ht   # 一个库，从空快照重放
./target/release/hyperion-bench bench/baseline.tsv    # 基准对参考表
cargo tree -p hyperion-kernel                   # 只有内核，没有依赖
```

基准协议、参考表与发布版的边界陈述在内核 README 中。交叉核对材料——Agda 与 Rzk 文件及其输出、以及可禁用 `ua-beta` 规则的内核副本——随内核公开，§6 的比较与 §3.4 的实验因此可以重复。

LaTeX 源码在 TeX Live 2025 最终环境中用 pdfLaTeX 单独编译，与论文附录的记录一致。

## 横幅的图

横幅是发布版的设计，不是论文的插图：七格玻璃格在纲领的极光上，每格对应架构的一个要素。中心格是可信核，11,972 行，无 `unsafe`。从顶部顺时针：严格 regime；含 `comp` 与 `Glue` 的立方 regime；作为定理的单价性（`isEquiv ua`）；高阶归纳类型与 Segal 形状；带区间 `2`、扩展类型与 tope 的有向 regime；以及内核之外的搜索，其每个答案都被重检。它不携带论文没有的声称。

## 引用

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

内核有自己的 DOI，[10.5281/zenodo.25180783](https://doi.org/10.5281/zenodo.25180783)；`CITATION.cff` 记录两个。

## 作者与 AI 的使用

WiseMotif.ai 是 AI 原生公司，本文所报告的研究与实现全程在 AI 辅助下完成，包括 GAI-MUA 引擎用于搜索、推理与形式验证。思想、框架与内核算法的理论出自作者，作者对论文负责。作品受版权保护。

## 许可

论文正文以 Creative Commons Attribution 4.0 International 许可发布（[`LICENSE`](LICENSE)），与其版权页一致。内核源码以 Apache License 2.0 发布。这些许可是两条 Zenodo 记录所载的许可。
