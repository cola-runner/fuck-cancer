# 核对记录：结直肠癌 · 英格兰补充

> 对象：`GB-ENG.md`（英文，2026-12-25 草稿）、`GB-ENG.zh-Hans.md`
>
> 做法：每个数字都在官方原文里亲眼看到才写；找不到的不写。我们自己归纳、加上的说明单独列出来，请审核者确认。

## 用了哪些原文

| 原文 | 怎么取的 | 取的日期 |
|---|---|---|
| NHS England，[Cancer Survival in England, cancers diagnosed 2018 to 2022, followed up to 2023](https://digital.nhs.uk/data-and-information/publications/statistical/cancer-survival-in-england/cancers-diagnosed-2018-to-2022-followed-up-to-2023)（最新一版；数据表标的发布日期是 2026-04-09） | **官网页面打不开**（见下面「没做到的」）。数字全部取自这一页链接的官方数据文件 [`cancer_survival_2018_2022.ods`](https://files.digital.nhs.uk/22/E31550/cancer_survival_2018_2022.ods)，这个文件是从 NHS 的文件服务器直接下载的 | 2026-12-25 |
| 同一页的摘要文字 | 官网打不开，读的是互联网档案馆（Internet Archive）2026-12-07 保存的副本。只用来确认：这是最新一版、数据文件的链接、数字是年龄标准化的净生存率、NHS England 说会重新计算以前年份的数字 | 2026-12-25 |
| Public Health England，[Cancer survival in England for patients diagnosed between 2014 and 2018, and followed up to 2019](https://www.gov.uk/government/statistics/cancer-survival-in-england-for-patients-diagnosed-between-2014-and-2018-and-followed-up-until-2019)（上一版，2021-11-16 更新） | gov.uk 上的正文网页和成人数据表 [`adultcancerfinal_ods_update051120.ods`](https://assets.publishing.service.gov.uk/media/5fa3e639d3bf7f03a6550dfc/adultcancerfinal_ods_update051120.ods)，都是直接下载 | 2026-12-25 |

gov.uk 上有一页[指向最新一版的索引](https://www.gov.uk/government/statistics/cancer-survival-in-england-cancer-survival-in-england-cancers-diagnosed-2018-to-2022-followed-up-to-2023)，确认最新一版由 NHS England 发布，覆盖 2018 到 2022 年确诊、随访到 2023 年。

两个数据文件都很大（解压后各 200 多 MB）。做法是用程序把每张工作表转成文本，再筛出需要的行。

## 每个数字的出处

### 按分期（15 个数字）

出处：2018–2022 版数据文件，工作表「Table 2」。筛选条件：NDRS Main Group = Bowel，NDRS Detailed Group = All Bowel，Age = All ages (15 to 99)，Years since diagnosis = 5，Standardisation type = Age-standardised。取「Net survival (%)」一列。括号里是原表的 95% 可信区间，后面是这一组的人数（Initial cohort）。

| 分期 | 男女合计（Persons） | 男性（Male） | 女性（Female） |
|---|---|---|---|
| 1 期 | 91.6（90.6–92.5），30,616 人 | 91.2（89.8–92.6），17,842 人 | 92.1（90.9–93.3），12,774 人 |
| 2 期 | 85.1（84.3–85.8），38,797 人 | 84.3（83.2–85.4），21,305 人 | 86.0（85.0–87.0），17,492 人 |
| 3 期 | 65.4（64.7–66.1），48,479 人 | 65.9（64.9–66.9），27,400 人 | 64.9（63.8–65.9），21,079 人 |
| 4 期 | 11.0（10.5–11.5），37,421 人 | 11.1（10.4–11.8），20,753 人 | 10.9（10.2–11.7），16,668 人 |
| 没有记录分期（Missing） | 45.8（44.7–46.9），25,877 人 | 45.5（43.9–47.1），13,635 人 | 46.3（44.8–47.9），12,242 人 |

- 1 期这一行，原表标的是「Age-standardised (4 age groups)」，其余几行是「5 age groups」。
- 还有一类「Unstageable」（没法分期，男女合计 61 人），原表没有给出数字（标为不可靠），正文没写。
- 「大约七分之一的人没有记录分期」：25,877 ÷ 181,251 = 14.3%，是我们算的。
- 开头那句话里的「大约十分之九」对应 91.6%，「大约十分之一」对应 11.0%。

### 所有分期合在一起（3 个数字）

出处：同一文件「Table 1」和「Table 2」的 All stages 行，All Bowel，年龄标准化，确诊后 5 年。两张表的数字一致。

| | 原表 |
|---|---|
| 男女合计 | 59.9（59.5–60.3），181,251 人 |
| 男性 | 60.0（59.4–60.5），100,966 人 |
| 女性 | 59.8（59.3–60.3），80,285 人 |

### 生存率的变化（14 个数字）

**前五行**出处：2014–2018 版数据文件，工作表「Table 2」（Trend estimates for one- and five-year net survival … 2006 to 2018）。取 Geography Type = Country（代码 E92000001，即英格兰）、Cancer Site = Colorectal、Sex = Persons 的两行。原表九个时期全在这里，正文只取了隔一个的五个：

| 时期 | 2006-2010 | 2007-2011 | 2008-2012 | 2009-2013 | 2010-2014 | 2011-2015 | 2012-2016 | 2013-2017 | 2014-2018 | Trend Estimate | 显著性 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 年 | 73.9 | 74.8 | 75.6 | 76.1 | 76.0 | 76.0 | 76.0 | 75.8 | 75.9 | 0.2 | \*\*\* |
| 5 年 | 56.2 | 56.5 | 57.7 | 57.8 | 57.4 | 56.9 | 56.9 | 56.1 | 56.5 | 0.0 | 没有标星 |

- 这张表用的是没有做年龄标准化的数字。原文件「Methods & Data Quality」写明：「Non-standardised estimates are used to estimate a trend」。
- 同一文件「Table 4」里，Colorectal、Persons、All ages、Non-standardised 的 5 年生存率也是 56.5（56.1–56.9），和趋势表最后一列一致。

**最后一行**（2018–2022 年）出处：2018–2022 版数据文件「Table 1」，All Bowel，Persons，All ages，Non-standardised：1 年 77.7（77.5–77.9），5 年 58.1（57.7–58.5）。

**年龄标准化的两个数字**：

- 58.7%：2014–2018 版正文「all stage combined 5-year net survival (58.7%) for colorectal cancer」；数据文件「Table 3」「Table 4」同为 58.7（58.3–59.1）。
- 59.9%：见上面「所有分期合在一起」。

「一直在每 100 人中 56 到 58 人之间」：九个旧时期加最新一期，最低 56.1，最高 58.1。

### 统计口径

| 我们写的 | 原文依据 |
|---|---|
| 净生存率的含义 | 2014–2018 版「Methods & Data Quality」：「Net survival is the survival of cancer patients compared with the expected survival of the general population (background mortality).」用的是 Pohar-Perme 估计方法 |
| 15 到 99 岁，2018 到 2022 年确诊，随访到 2023 年底 | 2018–2022 版数据文件「Title sheet」 |
| 数字做过年龄标准化 | 数据表「Standardisation type」一列；摘要页写「age-standardised net survival」。2014–2018 版说明权重用的是国际癌症生存标准（ICSS） |
| 大多数癌症用 TNM 分期 | 2014–2018 版正文：「TNM is the staging system used for most cancer sites.」 |
| 包括结肠、直肠、直肠乙状结肠交界 | 2018–2022 版数据表里，Bowel 下面的细分组是 Colon、Rectosigmoid junction、Rectum 和 All Bowel。2014–2018 版的 Colorectal 是 ICD-10 的 C18 到 C20 |
| NHS England 会重新计算以前年份的数字 | 摘要页（存档副本）「Upcoming statistics」：会公布「a re-calculated back series of adult and childhood cancer survival estimates for rolling 5-year cohorts from 2013 to 2017」 |

## 请审核者确认的地方

1. **官网页面没能直接打开**。数字来自官方数据文件，这一点可靠；但摘要页的文字是从存档副本读的。请审核者在自己的浏览器里打开官网那一页，确认内容一致，并看一下「Cancer survival by stage」那一章有没有我们该知道的说明。
2. **「All Bowel」的确切定义**没有看到。NHS 说明分组定义的那一页（NDRS standard cancer group definitions）也打不开。我们只按数据表里的细分组（结肠、直肠乙状结肠交界、直肠）来描述；它是否还包括别的（比如阑尾），请确认。
3. **新旧两版不能严格比较**。最新一版改用 NDRS 的癌症分组，上一版按 ICD-10 的 C18–C20。我们把「2018–2022 年 58.1%」接在旧的趋势表后面，并在正文里提醒了要小心比较。请确认这样放是否恰当，还是应该分开。
4. **「最近这些年变化不大」**是我们的概括，依据是官方趋势表的估计值（5 年：每年 0.0 个百分点，没有标显著性）。
5. **净生存率「和相对生存率意思很接近，只是算法不同」**是我们的说法，原文没有这样比较。
6. **「后几年确诊的人还没有随访满 5 年」**：这是从「2018 到 2022 年确诊、随访到 2023 年底」推出来的。2014–2018 版说明了这种情况下的算法（complete approach）；最新一版的方法说明我们没能打开。
7. **TNM 的版本**：没有找到用的是第几版。
8. **按分期的数字，两版很接近**（没有写进正文）：2014–2018 版「Table 3」Colorectal、Persons：1 期 92.6，2 期 84.4，3 期 65.6，4 期 10.3；最新一版：91.6、85.1、65.4、11.0。
9. **「上升不全是因为治疗变好」「合计数字没变不等于个人预测」**是按总框架第 6 节第 8 条写的说明，不是这两份报告的原话。
10. **「大约十分之九」「大约十分之一」「每 100 人中 60 人」「大约七分之一」**是四舍五入的说法。
11. **地区代码 `GB-ENG`**：这两份统计都只覆盖英格兰，不包括苏格兰、威尔士和北爱尔兰。

## 没做到的、没找到的

- **NHS England 官网（digital.nhs.uk）打不开**：网站有防机器人的验证，命令行和内置浏览器都被挡住。我们没有去绕过它，改为直接下载页面上链接的官方数据文件，并读存档副本。
- **几十年前的数字**：同一个官方系列里，我们能打开的最早只到 2006–2010 年。1970 年代以来的长期数字，在研究论文和慈善机构（Cancer Research UK）的网页上有，但不是同一个官方来源，按规则没有用。英国国家统计局（ONS）早年可能发布过更早的数据，这次没有找到能打开的原文。
- **上升或持平的原因**：两份报告都没有分析肠癌生存率的变化原因，正文没有写具体原因。
- **结肠癌、直肠癌分开的数字**：数据表里有，这次没有写进正文。

## 怎么核对的

- 2026-12-25 重新下载了两个数据文件和 gov.uk 的正文网页。
- 写完后，用程序把 `GB-ENG.md`、`GB-ENG.zh-Hans.md` 里的每个百分数，逐个和从数据表里筛出来的行比对。
- 这一页一共核对了 31 个数字：按分期 15 个，合计 3 个，趋势表 12 个，再加年龄标准化的 58.7%（59.9% 和合计里的是同一个，不重复计）。另有 2 个官方趋势估计值（0.0、0.2）。
