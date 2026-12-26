# 核对记录：肺癌 · 英格兰补充

> 对象：`GB-ENG.md`（英文，2026-12-25 草稿）、`GB-ENG.zh-Hans.md`
>
> 做法：每个数字都在官方原文里亲眼看到才写；找不到的不写。我们自己归纳、加上的说明单独列出来，请审核者确认。来源和读法沿用结直肠癌英格兰补充的核对记录（`content/cancers/colorectal/regions/GB-ENG.review-notes.md`）。

## 用了哪些原文

| 原文 | 怎么取的 | 取的日期 |
|---|---|---|
| NHS England，[Cancer Survival in England, cancers diagnosed 2018 to 2022, followed up to 2023](https://digital.nhs.uk/data-and-information/publications/statistical/cancer-survival-in-england/cancers-diagnosed-2018-to-2022-followed-up-to-2023)（最新一版；数据表标的发布日期是 2026-04-09） | **官网页面有防机器人验证，没有去打开，也没有绕**。数字全部取自这一页链接的官方数据文件 [`cancer_survival_2018_2022.ods`](https://files.digital.nhs.uk/22/E31550/cancer_survival_2018_2022.ods)，从 NHS 的文件服务器直接下载 | 2026-12-25 |
| 同一页的摘要文字 | 读的是互联网档案馆（Internet Archive）2026-12-07 保存的副本。只用来确认：数字是年龄标准化的净生存率；有些数字是无意中被隐去的；NHS England 说会重新计算以前年份的数字；摘要「Key Facts」里点名的两个肺癌数字 | 2026-12-25 |
| Public Health England，[Cancer survival in England for patients diagnosed between 2014 and 2018, and followed up to 2019](https://www.gov.uk/government/statistics/cancer-survival-in-england-for-patients-diagnosed-between-2014-and-2018-and-followed-up-until-2019)（上一版，2021-11-16 更新） | gov.uk 上的正文网页和成人数据表 [`adultcancerfinal_ods_update051120.ods`](https://assets.publishing.service.gov.uk/media/5fa3e639d3bf7f03a6550dfc/adultcancerfinal_ods_update051120.ods)，都是直接下载 | 2026-12-25 |

两个数据文件是 `.ods`（压缩的 XML）。做法：用 Python 标准库把每张工作表转成文本，再用程序按条件筛出需要的行。没有安装任何软件。

NHS 系列页的存档副本（2026-12-17）显示，2018–2022 年版仍是最新一版；说好的「重新计算的历年数字」还没有发布。

## 每个数字的出处

### 按分期（19 个数字）

出处：2018–2022 版数据文件，工作表「Table_2」。筛选条件：NDRS Main Group = Lung，NDRS Detailed Group = All Lung，Age = All ages (15 to 99)，Standardisation type = Age-standardised，Years since diagnosis = 1 或 5。取「Net survival (%)」一列。括号里是原表的 95% 可信区间。

| 分期 | 人数（男女合计） | 1 年，男女合计 | 5 年，男女合计 | 5 年，男性 | 5 年，女性 |
|---|---|---|---|---|---|
| 1 期 | 38,291 | 91.1（90.8–91.4） | 64.5（63.6–65.4） | 59.6（58.2–61.0），17,118 人 | 67.8（66.7–69.0），21,173 人 |
| 2 期 | 13,560 | 79.2（78.4–79.9） | 42.6（41.2–44.1） | 39.1（37.2–41.1），7,064 人 | 46.3（44.2–48.5），6,496 人 |
| 3 期 | 35,660 | 54.6（54.0–55.1） | 18.7（18.1–19.5） | 17.3（16.4–18.3），19,265 人 | 20.3（19.2–21.3），16,395 人 |
| 4 期 | 85,327 | 23.3（23.0–23.6） | 5.1（4.8–5.3） | 4.2（3.9–4.6），45,575 人 | 5.9（5.5–6.4），39,752 人 |
| 没有记录分期（Missing） | 17,552 | 36.6（35.8–37.4） | 19.6（18.6–20.6） | 15.3（14.1–16.7），9,363 人 | 原表标 [u]（不可靠，没有给出），8,189 人 |

- 年龄标准化用的年龄组数，各行不完全一样：有的标「5 age groups」，有的标「4 age groups」（比如 2 期男女合计的 5 年、1 期和 2 期男性的 5 年、1 到 3 期女性的 5 年）。
- 还有一类「Unstageable」（没法分期，男女合计 196 人），5 年年龄标准化数字原表没有给出，正文没写。
- 「超过十分之四在发现时已经是 4 期」：85,327 ÷ 190,586 = 44.8%；「大约五分之一是 1 期」：38,291 ÷ 190,586 = 20.1%；「大约每 100 人中 9 人没有记录分期」：17,552 ÷ 190,586 = 9.2%。这三个是我们算的。
- 开头那句话里的「超过十分之六」对应 64.5%，「大约二十分之一」对应 5.1%。
- 交叉核对：存档的摘要页「Key Facts」写「Survival at five years after diagnosis for lung cancer in males is 59.6% for stage 1 and 4.2% for stage 4」，和数据表一致。

### 所有分期合在一起（6 个数字）

出处：同一文件「Table_1」（All Lung，All ages，年龄标准化），和「Table_2」的 All stages 行一致。

| | 5 年 | 1 年 |
|---|---|---|
| 男女合计（190,586 人） | 23.3（23.0–23.6） | 47.9（47.6–48.1） |
| 男性（98,486 人） | 19.7（19.3–20.1） | 43.6（43.2–44.0），正文没写 |
| 女性（92,100 人） | 27.1（26.7–27.6） | 52.4（52.0–52.7），正文没写 |

按类型（Table_1，男女合计，All ages，年龄标准化，5 年）：

- Non-small cell lung cancer：25.0（24.7–25.3），173,565 人。
- Small cell lung cancer：7.5（6.9–8.1），17,021 人；这一行标的是「4 age groups」。

### 生存率的变化（14 个数字）

**前五行**出处：2014–2018 版数据文件，工作表「Table 2」（Trend estimates for one- and five-year net survival … 2006 to 2018）。取 Geography Type = Country（代码 E92000001，即英格兰）、Cancer Site = Lung、Sex = Persons 的两行。原表九个时期全在这里，正文取了隔一个的五个：

| 时期 | 2006-2010 | 2007-2011 | 2008-2012 | 2009-2013 | 2010-2014 | 2011-2015 | 2012-2016 | 2013-2017 | 2014-2018 | Trend Estimate | 显著性 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 年 | 29.8 | 31.2 | 32.5 | 33.7 | 34.8 | 36.1 | 37.2 | 38.2 | 39.4 | 1.2 | \*\*\* |
| 5 年 | 9.4 | 10.0 | 11.3 | 11.8 | 12.3 | 12.9 | 13.8 | 14.6 | 15.9 | 0.8 | \*\*\* |

- 这张表用的是没有做年龄标准化的数字（原文件「Methods & Data Quality」：「Non-standardised estimates are used to estimate a trend」）。\*\*\* 表示显著性水平 ≤ 0.001。
- 同一文件「Table 4」里，Lung、Persons、All ages、Non-standardised：1 年 39.4（39.2–39.7），5 年 15.9（15.6–16.1），和趋势表最后一列一致。
- 男性、女性分开的趋势（正文没写）：5 年，男性 8.5 → 13.2（每年 0.6，\*\*），女性 10.6 → 18.9（每年 1.0，\*\*\*）。

**最后一行**（2018–2022 年）出处：2018–2022 版「Table_1」，All Lung，Persons，All ages，Non-standardised：1 年 45.2（45.0–45.4），5 年 21.1（20.8–21.4）。

**年龄标准化的两个数字**：

- 17.6%：2014–2018 版「Table 3」「Table 4」，Lung，Persons，5 年年龄标准化 17.6（17.3–17.9）。
- 23.3%：见上面「所有分期合在一起」。

正文里的「大约每 100 人中 9 人」对应 9.4%，「16 人」对应 15.9%，「30 人」对应 29.8%，「39 人」对应 39.4%。

### 统计口径

| 我们写的 | 原文依据 |
|---|---|
| 净生存率的含义 | 2014–2018 版「Methods & Data Quality」：「Net survival is the survival of cancer patients compared with the expected survival of the general population (background mortality).」 |
| 15 到 99 岁，2018 到 2022 年确诊，随访到 2023 年底 | 2018–2022 版数据文件「Title_sheet」 |
| 数字做过年龄标准化 | 数据表「Standardisation type」一列；摘要页写「age-standardised net survival」 |
| 大多数癌症用 TNM 分期 | 2014–2018 版正文：「TNM is the staging system used for most cancer sites.」 |
| 有些数字是无意中漏掉的，以后补上 | 摘要页（存档副本）：「Certain estimates have been unintentionally suppressed in this publication due to increasing survival estimates. These will be included in the upcoming re-calculated back series of cancer survival estimates.」 |
| NHS England 会重新计算以前年份的数字 | 摘要页（存档副本）「Upcoming statistics」：「a re-calculated back series of adult and childhood cancer survival estimates for rolling 5-year cohorts from 2013 to 2017」 |
| 上一版的 Lung 指什么 | 2014–2018 版「Methods & Data Quality」：Lung = ICD-10 的 C33 和 C34（气管、支气管和肺） |

## 请审核者确认的地方

1. **官网页面没有直接打开**。数字来自官方数据文件，这一点可靠；摘要页的文字是从存档副本读的。请审核者在自己的浏览器里打开官网那一页，看一下「Cancer survival by stage」一章有没有我们该知道的说明。
2. **「All Lung」的确切定义**没有看到（NHS 说明分组定义的页面同样没有去打开）。数据表里 Lung 下面的细分组是 Non-small cell lung cancer、Small cell lung cancer 和 All Lung；173,565 + 17,021 = 190,586，正好等于 All Lung 的人数。它是否包括气管，请确认。
3. **新旧两版不能严格比较**。最新一版改用 NDRS 的癌症分组，上一版按 ICD-10 的 C33–C34。两版的人数接近（190,586 对 185,350）。我们把「2018–2022 年」接在旧的趋势表后面，并提醒了要小心比较。
4. **「在变好」**是我们的概括，依据是官方趋势表的估计值（5 年：每年 0.8 个百分点；1 年：每年 1.2 个百分点；都标 \*\*\*）。
5. **按分期的数字，两版相比都升了**（没有写进正文）：2014–2018 版「Table 3」Lung、Persons 的 5 年数字是 1 期 58.7、2 期 35.3、3 期 13.6、4 期 3.4；最新一版是 64.5、42.6、18.7、5.1。两版分组方法不同，只供参考。
6. **「显著，也就是说不太可能只是偶然」**是我们对原表星号的通俗解释。
7. **净生存率「和相对生存率意思很接近，只是算法不同」**是我们的说法，原文没有这样比较。
8. **「后几年确诊的人还没有随访满 5 年」**：从「2018 到 2022 年确诊、随访到 2023 年底」推出来的。
9. **TNM 的版本**：没有找到用的是第几版。
10. **「没有公布」的那一格**（没有记录分期的女性，5 年）：原表标 [u]、[note1]（按验证规则判为不够可靠）。摘要页说有些数字是因为生存率上升而被无意隐去的；具体这一格属于哪种情况，原文没有说。
11. **「上升不全是因为治疗变好」「合计数字不等于个人预测」**是按总框架第 6 节第 8 条写的说明，不是这两份报告的原话。两份报告都没有分析肺癌生存率上升的原因。
12. **「超过十分之六」「大约二十分之一」「超过十分之四」「大约五分之一」「每 100 人中 9、16、30、39、23、48 人」**是四舍五入的说法。
13. **地区代码 `GB-ENG`**：这两份统计都只覆盖英格兰，不包括苏格兰、威尔士和北爱尔兰。

## 没做到的、没找到的

- **NHS England 官网（digital.nhs.uk）页面**：有防机器人验证，没有去绕。
- **几十年前的数字**：同一个官方系列里，能打开的最早只到 2006–2010 年。
- **上升的原因**：两份报告都没有分析，正文没有写具体原因。

## 没写进正文、但原文里有的

- 非小细胞肺癌按分期（Table_2，男女合计，年龄标准化，5 年）：1 期 64.8，2 期 43.2，3 期 19.3，4 期 5.4。
- 小细胞肺癌按分期：5 年的年龄标准化数字只有 3 期给出（15.1），1、2、4 期都标 [u]；1 年的有：1 期 82.9，2 期 74.3，3 期 51.5，4 期 19.2。没有做年龄标准化的 5 年数字：1 期 38.0，2 期 22.9，3 期 14.5，4 期 2.5。
- 各期没有做年龄标准化的数字、总体生存率（overall survival）、按年龄和按贫困程度的数字，数据表里都有。

## 怎么核对的

- 2026-12-25 重新下载了两个数据文件、gov.uk 的正文网页和摘要页的存档副本。
- 用程序从数据表里按上面的条件筛出各行，存成文本；写完后，再用程序把 `GB-ENG.md`、`GB-ENG.zh-Hans.md` 里的每个百分数，逐个和筛出来的行、和本记录比对；中英文两版的数字、表格、年份逐项相同。
- 这一页一共核对了 38 个百分数：按分期 19 个，合计 6 个（23.3%、19.7%、27.1%、47.9%、25.0%、7.5%），趋势表 12 个，再加年龄标准化的 17.6%（23.3% 和合计里的是同一个，不重复计）。另有 2 个官方趋势估计值（0.8、1.2）。
