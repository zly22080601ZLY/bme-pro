# 参数溯源核验记录（2026-12-15）

> 对应外部清单 `文献查找/文献支撑清单_v1.md` 的 H1–H5 与参数溯源部分。
> 范围：只核当前分支 `d-w2-s4s5` 的交付稿、代码注释与本地文献库；不改 A 线文件（`src/adlight/config.py`、`docs/20-layers/decision/` 归 A，见 `docs/00-report/team.md`）。
> 原则：文献只给方向/区间时不写成数值来源；报告正文与代码注释分开判定。

## 1. H1–H5 复核

| 项 | 本次核到的事实 | 判定与归属 |
|---|---|---|
| H1 `ad_discount = 0.6` | `config.py:57-58` 注释写「LIT, La Morgia 2016 / Herljevic 2005」；两文仅支持「老年眼短波透过下降 / AD mRGC 减少」的机制方向。Kim 2014（健康老年，褪黑素中点相位标记，2 h、2000–8000 lx）为相移幅度与方向无显著年龄差异。当前交付稿 §3 只引这两条支撑机制句，**未**出现「0.5–0.7 折」的数值句；该数值句在 2026-12-01 中期报告稿中。 | 代码注释须改标 SET；中期稿数值句不可作为文献区间。A 线改注释；终稿措辞由 D 线在整合时处理 |
| H2 PRC 峰位 | 当前 `config.py:38` 注释写「LIT, Khalsa 2003」，取值 3.7/16.2；Khalsa 2003 原文为 4.05/19.38（且其 0 点是「褪黑素中点 + 2 h」的假定 CBTmin）。当前交付稿不写 3.7/16.2，只写「以 CBTmin 为原点、引文按原文坐标不换算」；中期的 5.0/17.5 明标为设定值。 | 错在代码注释与二手示例（本目录 README 已改）。改标 SET，不改成 4.05/19.38（换的仍是一个假设） |
| H3 `d50` 与上限 | `main` / 当前 W2 分支 `d50 = 3.0`；只有 `origin/a1-dose` 与 `origin/a-target-baseline` 改成 `d50 = 1.0`（后者另设 `max_executable_dose = 1.5`）。`prc_model.py` 现写符号式 `K(D)=D/(D+D50)`，不是写死 3；`docs/20-layers/decision/README.md:45` 仍写 `D/(D+3)`、`:68` 仍写上限 15。交付稿 §3.6 的「本项目的 3 kEDI·h」指代不明。 | 属分支口径与 A 线文档未同步，不是单一错数；D 线不碰代码，列入交接 |
| H4 03:30 基线 | Duffy 1998 表 1：健康老年觉醒−CBTmin = 1:44（1.73 h），青年 2:18（2.30 h）；老年组个体 SD = 1.67 h。按 06:30 起床推得 04:46，与 03:30 差 1.27 h，但小于老年组个体 SD。当前交付稿 §5.2 已引 Duffy 与 1.67 h、并说明跨量限制，但**未**明写 03:30 与 04:46 的差值。 | 属「未标定的建模假设」而非算术错；终稿应补一句显式声明，不宜擅自把 3 h 改 2 h |
| H5 Δ1/Δ2 与 `sigma_thermal = 0.6` | `lag_peak = 1.5`、`lag_fall = 1.0`、`sigma_thermal = 0.6` 在 `config.py` 均标 SET；无直接文献给出这两滞后。Klerman 2002 的 CBT 相位标记 SD≈0.78 h，故 0.6 偏乐观。当前交付稿 §5.4 已写明「温度通道的前提未被验证」，未把 0.6 写成实测。 | 代码设定值偏乐观；报告已加限定，但终稿若提到「温度通道提精度」须保留条件句 |

## 2. 外部清单自身需更正之处

1. `refs_new_verified.bib` 与清单 §7.2 的 key `proverncio2000` 拼写错误，应为 `provencio2000`（BibTeX 大小写与拼写敏感）。
2. 清单称「La Morgia 2016 在 bib 里没有」不实：本地 `refs.bib` 第 192 行 `lamorgia2016`、第 204 行 `herljevic2005` 均在 27 条中。
3. 清单称 `prc_model.py` 还写 `D/(D+3)` 不实；该文件为符号式 `D/(D+D50)`，仅 `decision/README.md` 残留 `D+3`。
4. 清单称「config 已改成 1.0」仅在 `a1-dose`/`a-target-baseline` 成立；`main` 与当前 W2 分支仍为 3.0。
5. 清单未提 Duffy 老年组个体 SD 1.67 h，也未提 Khalsa 的 0 点本身是假定 CBTmin。

## 3. 本分支 D 线已改 / 未改

- 已改：`docs/10-literature/README.md` 的 `advance_peak` 示例由「LIT Khalsa 2003」改为「SET，Khalsa 原文 4.05/19.38 仅作形态参考」。
- 未改：`src/adlight/config.py`、`docs/20-layers/decision/README.md`（A 线 owner，按 `CONTRIBUTING.md` 不越界；待办已通过仓库 Issue 交接）。
- 未改：交付稿正文。H4 的 03:30 声明、§3.6「3 kEDI·h」指代、H1 的设定值口径，留待 D6 终稿整合时统一处理（并联动 docx 导出）。
