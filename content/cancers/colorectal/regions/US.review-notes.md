# 核对记录：结直肠癌 · 美国补充

> 对象：`US.md`（英文，2026-12-25 草稿）、`US.zh-Hans.md`
>
> 做法：每个数字都在官方原文里亲眼看到才写；找不到的不写。我们自己归纳、加上的说明单独列出来，请审核者确认。

## 用了哪些原文

| 原文 | 怎么取的 | 取的日期 |
|---|---|---|
| SEER，[Colorectal Cancer — Cancer Stat Facts](https://seer.cancer.gov/statfacts/html/colorect.html) | 直接下载网页，转成文字后查 | 2026-12-25 |
| [SEER\*Explorer](https://seer.cancer.gov/statistics-network/explorer/)：Colon and Rectum (including Appendix)，Survival | 用浏览器打开，读页面上的数据表和脚注。页面标明 2026-12-01 更新，数据是「SEER Incidence Data, November 2025 Submission (1975-2023)」 | 2026-12-25 |

## 每个数字的出处

### 按分期（4 个数字）

| 我们写的 | 原文 | 在哪里 |
|---|---|---|
| 局限期 91.3% | Localized（Confined to Primary Site）91.3% | Stat Facts「Survival by Stage」一节的表；图下注明「5-Year Relative Survival, SEER 21 (Excluding IL) 2016–2022, All Races, Both Sexes by SEER Combined Summary Stage」 |
| 区域期 75.2% | Regional（Spread to Regional Lymph Nodes）75.2% | 同上 |
| 远处转移 16.9% | Distant（Cancer Has Metastasized）16.9% | 同上 |
| 不明 49.7% | Unknown（Unstaged）49.7% | 同上 |

第二处核对：SEER\*Explorer「SEER 5-Year Relative Survival Rates, 2016-2022, By Stage at Diagnosis, Both Sexes, All Races / Ethnicities, All Ages」的数据表，四个数字完全一样，并带 95% 可信区间：局限 91.3（91.0–91.6），区域 75.2（74.8–75.5），远处 16.9（16.5–17.2），未分期 49.7（48.8–50.6）。

开头那句话里的「大约十分之九」对应 91.3%，「每 100 人中 17 人」对应 16.9%。

### 所有分期合在一起（1 个数字）

| 我们写的 | 原文 | 在哪里 |
|---|---|---|
| 65.4% | 5-Year Relative Survival 65.4%，「Based on data from SEER 21 (Excluding IL) 2016–2022」 | Stat Facts「Survival Statistics」一节，以及页面顶部「At a Glance」 |

### 生存率的变化（6 个表内数字，加 2 个范围端点）

出处：Stat Facts「Changes Over Time」一节，图下「View Data Table」的数据表，最后两列「5-Year Relative Survival — SEER 8」的 Observed（实际观察值）。图注：「SEER 8 5-Year Relative Survival Percent from 1975–2018, All Races, Both Sexes」。

| 年份 | 原文（观察值） | 我们写的 | 原文同一行的模型趋势值（没用） |
|---|---|---|---|
| 1975 | 49.41% | 49.4% | 48.63% |
| 1980 | 52.09% | 52.1% | 53.56% |
| 1990 | 62.30% | 62.3% | 62.59% |
| 2000 | 65.72% | 65.7% | 65.63% |
| 2010 | 67.09% | 67.1% | 67.70% |
| 2018 | 67.73% | 67.7% | 68.04% |

- 「2000 到 2018 年之间在 65.7% 到 69.0% 之间」：用程序把数据表 2000 到 2018 年的 19 个观察值全读出来，最低是 2000 年的 65.72%，最高是 2016 年的 69.04%。
- 观察值只到 2018 年；2019 到 2023 年只有模型推算值（68.08% 到 68.25%），没有用。
- 正文里的「每 100 人中 49、66、68 人」分别对应 49.41%、65.72%、67.73%。

### 统计口径

| 我们写的 | 原文依据 |
|---|---|
| 相对生存率的含义 | Stat Facts：「Relative survival is an estimate of the percentage of patients who would be expected to survive the effects of their cancer. It excludes the risk of dying from other causes.」（我们用自己的话转述） |
| 21 个登记地区，不含伊利诺伊州 | Stat Facts 和 SEER\*Explorer 都写「SEER 21 (Excluding IL)」/「SEER 21 registries (excluding Illinois)」 |
| 历年变化来自 SEER 8 | 数据表列名「5-Year Relative Survival — SEER 8」 |
| 历年变化是按确诊年份算的 | Stat Facts 的表只写「Year」。SEER\*Explorer 同类图的横轴写明「Year of Diagnosis」，方法说明里写「people diagnosed in one calendar year compared to the prior year」。据此判断是确诊年份 |
| 分期用的是 SEER 的概括分期 | Stat Facts：「by SEER Combined Summary Stage」；SEER\*Explorer：「Combined Summary Stage (2004+) recode, created from SEER Combined Summary Stage 2000 (2004-2017) & Derived Summary Stage 2018 (2018+)」 |
| 局限期「有时被称为 1 期」 | Stat Facts：「it is localized (sometimes referred to as stage 1)」 |
| 没说做过年龄标准化 | Stat Facts 里「Rates are Age-Adjusted」说的是发病率和死亡率；生存率没有这样写。SEER\*Explorer 的生存数据表也没写年龄标准化，只写「All Ages」 |

## 请审核者确认的地方

1. **三档和 I 到 IV 期的对应**。SEER 原文只说了一句：局限期「有时被称为 1 期」。「区域期最接近 III 期」「远处转移最接近 IV 期」「II 期没法干净地归到某一档」是我们拿 SEER 表里的简短说明（区域 = 扩散到区域淋巴结；远处 = 已经转移），对照主页的分期表推出来的，不是 SEER 的原话。实际上 II 期按肿瘤有没有长出肠壁，可能落在局限期，也可能落在区域期。请确认这样写会不会误导。
2. **「2016–2022」指什么**。SEER 只标了「2016–2022」，没在这两页上写明是确诊年份还是随访年份。我们在正文里写成「2016 到 2022 年的数据」，没有写「2016 到 2022 年确诊的人」。
3. **「大部分的上升发生在 2000 年前后以前，之后变化不大」**是我们看数据表得出的概括（1975 年 49.4%，2000 年 65.7%，2018 年 67.7%）。SEER\*Explorer 用 SEER 21 的数据（2000 年以后）做的分段趋势是：2000–2008 每年升 0.4 个百分点，2008–2011 每年降 0.3，2011–2017 每年升 0.3，2017–2022 每年降 0.3（后面几年含推算）。两者大体一致：2000 年以后有升有降，总体变化小。
4. **67.7%（SEER 8，2018 年确诊）和 65.4%（SEER 21，2016–2022）不是同一组登记处**，我们在正文里提醒了不能理解成下降。请确认这样解释是否恰当。
5. **「上升不全是因为治疗变好，发现得早本身就会让数字好看」「合计数字没变不等于个人预测」**是按总框架第 6 节第 8 条写的说明，不是 SEER 这一页的原话（主页的同名小节引的是 NCI 的 Understanding Cancer Prognosis）。
6. **「SEER 收集的是美国部分地区的数据，不是全国的」**：依据是数据来自「SEER 21 registries」这一说法。SEER 覆盖全美多大比例的人口，这次没有查，所以没写。
7. **统计范围包括阑尾**：SEER\*Explorer 上这个癌种叫「Colon and Rectum (including Appendix)」。Stat Facts 页面上没有提。正文里没写这一点，请确认要不要加。
8. **「大约十分之九」「每 100 人中 17 / 49 / 66 / 68 / 65 人」**是四舍五入的说法。
9. **「SEER 8 是范围较小、历史较长的一组登记处，记录追溯到 1975 年」**：依据是这组数据从 1975 年开始、名字是 SEER 8；SEER 8 具体包括哪些地区，这次没有查。

## 没找到、所以没写的

- **按 I 到 IV 期（AJCC 分期）的美国全国生存率**：SEER 的这两个页面只按局限、区域、远处三档给。
- **上升的原因**：SEER 这一页没有分析生存率为什么上升，所以正文没有写任何「因为某种治疗」之类的具体原因。
- **结肠癌和直肠癌分开、男女分开的数字**：SEER\*Explorer 上有，这次没有摘。

## 怎么核对的

- 2026-12-25 重新下载了 Stat Facts 网页，用程序把网页里的表格读出来，再和 `US.md`、`US.zh-Hans.md` 里的每个数字逐个比对。
- 按分期的 4 个数字，又在 SEER\*Explorer 上对了第二遍。
- 这一页一共核对了 11 个不同的数字（按分期 4 个，合计 1 个，历年 6 个），外加 2 个范围端点（65.7%、69.0%）。
