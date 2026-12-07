# 黎曼猜想的证明---简体中文版
Based on the proof of the Riemann Hypothesis jointly published by Levent Alpöge and Claude, synthesize existing reading guides, citations, and derivations to provide a 294-page Simplified Chinese version of the proof that is accessible to Chinese-speaking human readers, along with the original source code.

# Riemann Hypothesis in Lean — by Levent Alpöge (with Claude)

> **The proof in this repository is the work of [Levent Alpöge](https://alpo.ge/).**
> On 2026-11-20 he announced that, working with Claude, he had found a proof of the Riemann Hypothesis that extends to the Generalized Riemann Hypothesis (for Dirichlet L-functions), and that the argument is fully formalized in Lean without assumptions.
> All credit belongs to Levent Alpöge (and Claude). This repository is an unmodified mirror of the Lean code he published, put on GitHub so that people and agents can browse, clone and check it.
>
> 本仓库只是镜像：证明由数学家 Levent Alpöge（和 Claude 合作）完成，署名与一切功劳归他。代码原样搬运，没有改动。

- Announcement (4 pages): https://alpo.ge/remark.pdf

- Original download: https://alpo.ge/lean.tar.gz.part01 … https://alpo.ge/lean.tar.gz.part14

- Merged archive in this repo's [Releases](https://github.com/CocoSgt/riemann-hypothesis-lean/releases/tag/v2026-11-20)

- Lean 源码下载（本仓库 Release，推荐）：[lean-2026-11-20](https://github.com/herowu001/riemann-hypothesis-294zh/releases/tag/lean-2026-11-20)

  | 文件 | 大小 | 下载 |
  |---|---|---|
  | riemann-hypothesis-lean-2026-11-20.zip | 368.7 MB | [Download](https://github.com/herowu001/riemann-hypothesis-294zh/releases/download/lean-2026-11-20/riemann-hypothesis-lean-2026-11-20.zip) |
  | riemann-hypothesis-lean-2026-11-20.tar.gz | 223.8 MB | [Download](https://github.com/herowu001/riemann-hypothesis-294zh/releases/download/lean-2026-11-20/riemann-hypothesis-lean-2026-11-20.tar.gz) |
  | lean.tar.gz | 228.2 MB | [Download](https://github.com/herowu001/riemann-hypothesis-294zh/releases/download/lean-2026-11-20/lean.tar.gz) |

  同样的文件也在 [`src/`](https://github.com/herowu001/riemann-hypothesis-294zh/tree/main/src) 目录中（Git LFS 存储，`git clone` 前需安装 git-lfs）。SHA-256 校验值见 Release 说明。

  简体中文版黎曼猜想证明借助Claude，并且参考汇总了1736页的grh.pdf版[Releases](https://github.com/herowu001/riemann-hypothesis-294zh/blob/main/grh1736.pdf)、1061页的TheordinaryRiemannHypothesisargumentinthesuppliedLean.pdf[Releases](https://github.com/herowu001/riemann-hypothesis-294zh/blob/main/TheordinaryRiemannHypothesisargumentinthesuppliedLean.pdf)版以及164页的zeta-paper164.pdf版[Releases](https://github.com/herowu001/riemann-hypothesis-294zh/blob/main/zeta-paper164.pdf)

  ####  黎曼猜想的证明---简体中文版一共有294页，简称294ZH版[Download](https://github.com/herowu001/riemann-hypothesis-294zh/blob/main/proof-of-GRH_294ZH.pdf)

**Status.** As of mirroring (2026-11-20), no independent build or review of this code has been published. Treat it as a claimed proof until it has been compiled and checked.

---

## src suggested procedure

To understand the argument, follow the proof terms downward: `Supplements/Kernels/MainTheorems.lean` → `Formalism.VW.rh_of_every` and `UpperTheory.FinalTheorems.everyCharacter` (search with `grep -rn "theorem rh_of_every\|everyCharacter" src`). The author's own outline of the ideas (Stepanov-style multiplicity via chains of theta lifts of length about √X, Iwasawa towers, Rallis seesaw, Bost slope inequality, …) is in [remark.pdf](https://alpo.ge/remark.pdf).

## Credit and license

The mathematics and the Lean code are by **Levent Alpöge**, working with Claude. The original archive was published at https://alpo.ge/ without a stated license; this mirror adds no license of its own and claims no authorship. If the author asks for this mirror to be changed or removed, it will be.
