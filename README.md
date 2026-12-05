# 非平衡统计力学涨落定理：Jarzynski 等式、Crooks 定理与熵产生的时间反演对称

- 日期 / date: 2026-12-05 21:09 (Asia/Shanghai)
- 学科 / field: Physics（物理学）
- 状态 / status: Open — 形式化表述，未证明 / formal statement, NOT proved

## 研究背景

经典热力学第二定律以系综平均形式表述：有限过程的平均功不小于自由能差。涨落定理（fluctuation theorems, FT）把这一结论推广到任意远离平衡、有限时间尺度上的随机涨落层级：在被驱动远离平衡的微观系统中，熵产生（或耗散功）的概率分布满足严格的时间反演对称关系，“违背第二定律”的涨落按指数律被抑制。

里程碑与关键研究者：

- 1993 年，Evans、Cohen 与 Morriss 通过剪切流分子动力学模拟首次提出稳态熵产生涨落定理；1994 年 Evans 与 Searles 给出瞬态涨落定理的形式证明。
- 1995 年，Gallavotti 与 Cohen 在混沌假设下证明稳态涨落定理（Phys. Rev. Lett. 74, 2694, 1995）。
- 1997 年，Christopher Jarzynski（马里兰大学帕克分校杰出大学教授）导出连接非平衡功与平衡自由能差的等式（Phys. Rev. Lett. 78, 2690–2693, 1997）；该工作获 2019 年 APS Lars Onsager Prize，Jarzynski 于 2020 年当选美国国家科学院院士。
- 1998 年，Gavin E. Crooks（加州大学伯克利分校，导师 David Chandler）导出正向与逆向轨迹概率之间的 Crooks 涨落定理；Jarzynski 等式可视为其推论。
- 实验验证：Wang 等 2002 年用光镊操控胶体颗粒观测到涨落关系；Collin、Ritort、Jarzynski、Smith、Tinoco 与 Bustamante 2005 年在 Nature 437, 231–234 上验证 Crooks 定理并回收 RNA 折叠自由能。

该方向把平衡态统计力学拓展到有限速率过程，广泛支撑单分子生物物理、人工分子机器、纳米系统热力学与自由能计算方法。

## 待解命题

核心待表述命题：对一个从平衡态 A 驱动到平衡态 B 的微观随机过程，非平衡功 W 的概率分布满足：

- Jarzynski 等式：⟨ exp(-β W) ⟩ = exp(-β ΔF)，其中 β = 1/(k_B T)，ΔF 为两平衡态自由能差；由 Jensen 不等式可恢复 Clausius 不等式 ⟨W⟩ ≥ ΔF。
- Crooks 关系：P_F(W) / P_R(-W) = exp[β(W - ΔF)]，即正向过程耗散功 W 的概率与逆向过程反向功 -W 的概率之比由指数因子给出。
- 更一般地，熵产生 σ 的概率分布满足 P(+σ)/P(-σ) ≈ exp(τ σ)，刻画时间反演对称在非平衡稳态中的破缺程度。

在 Lean 4 中目前仅登记开放目标 stub；上述等式的严格数学形式化、在连续态随机动力学与马尔可夫链上的统一证明，以及量子涨落定理的对应表述，均属未完成工作。

## 预期贡献

若形式化与推广得以完成，可为小系统热力学与信息热力学提供可审计的统计力学基础；为单分子拉伸、分子机器与纳米器件的自由能/功测量给出严格不等式与等式边界；为非平衡稳态、量子热机与信息擦除功耗研究提供形式化参照。

## 局限与风险

- 现有定理多建立在微观可逆、马尔可夫或混沌假设之上；对含记忆、非马尔可夫、强关联或量子开放系统的推广边界仍在研究。
- 涨落定理是统计关系，不违反热力学第二定律；小概率“反向涨落”被指数抑制，不构成宏观永动机依据。
- 云端运行环境无 Lean 工具链与 Mathlib 缓存，不保证 lake build 通过；Topic.lean 中的 sorry 不代表证明已完成。
- 本仓库“有望获奖”是基于公开研究热度、影响力与既有奖项（Onsager Prize、NAS 院士等）的选题判断，不构成获奖预测，也不代表原创科研结论。

## 关键资料 References

- C. Jarzynski, “Nonequilibrium equality for free energy differences”, Phys. Rev. Lett. 78, 2690–2693 (1997), DOI: 10.1103/PhysRevLett.78.2690 — https://doi.org/10.1103/PhysRevLett.78.2690
- UMD Physics, Christopher Jarzynski biography (Onsager Prize 2019, NAS 2020) — https://umdphysics.umd.edu/people/faculty/current/itemlist/tag/ai.html
- National Academy of Sciences, Christopher Jarzynski biosketch — https://www.nasonline.org/member-directory/members/20049453.html
- G. E. Crooks, “Entropy production fluctuation theorem and the nonequilibrium work relation for free energy differences”, arXiv cond-mat/9901352 — https://arxiv.org/pdf/cond-mat/9901352
- ETH Zürich lecture notes, Fluctuation theorems (Gallavotti-Cohen, PRL 74, 2694, 1995) — https://edu.itp.phys.ethz.ch/fs09/ism/Beaud.pdf
- ANU Open Research Repository, Chapter 3: The Fluctuation Theorem (Evans, Cohen, Morriss 1993; Evans & Searles 1994) — https://openresearch-repository.anu.edu.au/bitstream/1885/46235/22/05chapter3.pdf
- Royal Society Biographical Memoirs, David Chandler (Crooks thesis advisor; Jarzynski/Crooks lineage) — https://royalsocietypublishing.org/rsbm/article/doi/10.1098/rsbm.2019.0046/116086/David-Chandler-15-October-1944-18-April-2017David
- Collin et al., “Verification of the Crooks fluctuation theorem and recovery of RNA folding free energies”, Nature 437, 231–234 (2005).

## 仓库结构

- README.md：中文摘要（本文件）。
- README.en.md：英文摘要，与中文章节逐条对齐。
- Topic.lean：Lean 4 开放命题 stub（namespace NobelDaily）。
- lakefile.toml：Lake 工程配置，lean_lib 名 NobelDaily。
- lean-toolchain：Lean 4 工具链版本 leanprover/lean4:v4.37.0-rc1。
- .gitignore：忽略 .lake、*.olean、*.ilean、lake-manifest.json、.lakebuild。
- CHANGELOG.md：版本变更记录（中英双语）。

## 许可

本仓库代码与文档采用 Apache-2.0 许可证；文献事实以 References 所列公开来源为准。
