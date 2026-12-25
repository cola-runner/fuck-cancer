# 核对记录：乳腺癌

> 对象：`en.md`（英文主版本，2026-12-25 草稿，目前写了开头、「还能活多久」和「怎么治」）、`zh-Hans.md`、`regions/SG.md`、`regions/SG.zh-Hans.md`、`regions/US.md`、`regions/US.zh-Hans.md`
>
> 做法：每一句话都找到原文依据；找不到的，或者是我们自己归纳、加上的说明，单独列出来，请审核者确认。所有来源都是 2026-12-25 重新下载的，数字和药名对着下载下来的原文逐条核对。

## 先说明一件事：NCI 的乳腺癌资料改版了

任务原定的来源是 NCI 的「Breast Cancer Treatment (PDQ®)–Patient Version」和「Male Breast Cancer Treatment (PDQ®)–Patient Version」。2026-12-25 打开时，这两个网址已经自动跳转：

- `/types/breast/patient/breast-treatment-pdq` → `/types/breast/treatment`（Breast Cancer Treatment）
- `/types/breast/patient/male-breast-treatment-pdq` → `/types/breast/male-breast-cancer`（Male Breast Cancer）

NCI 把原来的一整篇患者版摘要，拆成了一组分开的页面（分期、生物标志物、手术、放疗、化疗、内分泌治疗、靶向治疗、免疫治疗、按分期治疗、预后和生存率等）。所以这一页依据的是这组新页面，一共 17 个，都列在 `en.md` 开头的 `sources` 里。这些页面不再叫 PDQ，我们也没有用这个名字。除了两个只起目录作用的页面（Breast Cancer Treatment、Breast Cancer Surgery），每个页面底部都写着：转载须注明来源是 NCI。

## 主版本：对得上的

| 段落 | 我们写的（摘要） | 原文依据 |
|---|---|---|
| 开头 | 乳腺癌从乳房开始，可能一侧或两侧；细胞不受控制地生长，形成肿瘤，可能扩散；大多数从导管开始，有些从小叶开始；主要是 45 岁以上的女性 | NCI，What Is Breast Cancer?："It can start in one or both breasts"；"Most breast cancers are ductal cancers"；"mostly affects females aged 45 and older" |
| 开头 · 男性 | 男性也有乳腺组织，也会得；在美国每 100 例里不到 1 例；治疗通常和女性一样 | NCI，Male Breast Cancer："Fewer than 1 in 100 breast cancers in the United States occur in men"；"usually treated in the same way as breast cancer in women" |
| 开头 | 这一页的生存数字说的是女性 | NCI，Breast Cancer Prognosis and Survival Rates："The survival statistics on this page refer to women"；SEER 的页面是 Female Breast Cancer；新加坡用的是女性的表 |
| 还能活多久 · 开头 | 想知道病有多严重、活下来的机会；想知道多少由你决定 | NCI，Breast Cancer Prognosis and Survival Rates；Understanding Cancer Prognosis |
| 简单地说 | 总的来说生存情况好 | SEER："Overall, female breast cancer survival is good" |
| 简单地说 | 只在乳房里时，5 年后几乎所有人还活着，新加坡和美国都是；到了附近淋巴结，大多数人还活着；到了远处，低得多 | SEER：局限 100.0%、区域 87.5%、远处 33.8%；新加坡专刊附录 E2：I 期 100.1%、II 期 89.5%、III 期 73.3%、IV 期 27.0% |
| 简单地说 | 扩散以后仍有很多治疗；目标往往是控制住癌；有些人能带着它活很多年 | NCI，Metastatic Breast Cancer："Some people can live for years with metastatic breast cancer that is well controlled" |
| 是不是在变好 | 新加坡 1973–1977 年约 50%，2019–2023 年约 84%；美国 1975 年约 76%，2018 年约 94% | 新加坡年报 2023，表 3.1.2 和第 3 章正文（49.9% → 84.2%）；SEER 数据表，SEER 8 实际观察值（76.16% → 93.86%） |
| 是不是在变好 | 上升不全是因为治疗进步；发现得早本身会让生存时间看起来更长；筛查 | 新加坡专刊第 7.5 节（lead-time bias）；第 9.7 节："most likely attributable to the introduction of population-based breast cancer screening and the systemic use of adjuvant therapies" |
| 是不是在变好 | 死亡率也在降：美国 1989 年约 33，2024 年约 19（每年每 10 万女性，按年龄调整）；新加坡 14.2 → 11.7 | SEER 数据表（Death Rate — U.S.：1989 年 33.25，是表里最高的一年；2024 年 18.65）；新加坡年报 2023 第 3 章："ASMR for breast cancer declined from 14.2 to 11.7 per 100,000" |
| 是不是在变好 | 新治疗的效果要过好几年才能在数字里看到 | NCI，Breast Cancer Prognosis and Survival Rates："it takes several years to see the effect of newer and better treatments" |
| 分期 | 0 期到 IV 期分别是什么意思 | NCI，Stages of Breast Cancer，各期开头的那句话 |
| 分期 | 分期由 TNM、分级、生物标志物三样合起来定；T、N、M 的意思；1 级到 3 级；I 到 III 期还会细分 | NCI，Stages of Breast Cancer："a combination of three factors: TNM … value, grade, and biomarker status" |
| 分期 | 早期 = I 期、IIA 期和一部分 IIB 期；局部晚期 = 另一部分 IIB 期和 III 期；晚期或转移性 = IV 期 | NCI，Breast Cancer Treatment by Stage；Metastatic Breast Cancer |
| 其他因素 | 7 条：类型、大小和扩散、分级、生物标志物、个人情况、对治疗的反应、基因表达检测 | NCI，Breast Cancer Prognosis and Survival Rates，"Many factors affect your breast cancer prognosis" |
| 激素受体 | 受体和雌激素、孕激素结合，激素促使癌生长；HR 阳性、ER 阳性、PR 阳性；约 80% 是 HR 阳性；HR 阳性常用内分泌治疗；HR 阴性对内分泌治疗没有反应，可以用化疗等 | NCI，Tests for Breast Cancer Biomarkers；Hormone Therapy for Breast Cancer："About 80% of people diagnosed with breast cancer have HR-positive cancers" |
| HER2 | 帮助控制乳腺细胞生长的蛋白；太多时细胞长得快；HER2 阳性更容易长得快；有针对 HER2 的药 | NCI，Tests for Breast Cancer Biomarkers，"Breast cancer HER2 status" |
| 三阴性 | ER 阴性、PR 阴性、HER2 阴性；比大多数其他类型更容易复发；没有常用的靶点，但有治疗可用，包括化疗和免疫治疗 | NCI，Types of Breast Cancer；Triple-Negative Breast Cancer Treatment；Tests for Breast Cancer Biomarkers 的分型表 |
| 现在能做的一件事 | 5 个问题 | 4 个出自 NCI，Questions to Ask Your Doctor about Your Diagnosis，原话照搬；问激素受体和 HER2 的那个是我们加的（页面上写明了） |

## 主版本「怎么治」：对得上的

| 段落 | 我们写的（摘要） | 原文依据 |
|---|---|---|
| 开头 | 看分期、类型、有没有绝经、有没有怀孕、年龄和身体状况、个人意愿；一起定方案；大多数人不止一种治疗 | NCI，Breast Cancer Treatment by Stage，"Other factors that will be considered" |
| 治疗能做什么 | 大多数人做手术；术前化疗或靶向治疗让肿瘤缩小，有些人因此能保乳；术后放疗降低在乳房或胸壁复发的机会；术后化疗杀掉残留的癌细胞；内分泌治疗用满 5 年或更久，大大降低复发和死于乳腺癌的风险；转移后以控制为目标，可能要换药；放疗减轻症状；姑息治疗任何阶段都可以做 | NCI，Breast Cancer Surgery；Breast Cancer Treatment by Stage；Chemotherapy for Breast Cancer；Hormone Therapy for Breast Cancer（"How effective is hormone therapy?"）；Metastatic Breast Cancer |
| 主要的治疗方式 | 局部治疗和全身治疗；保乳手术和乳房切除术的定义；前哨淋巴结活检；放疗、化疗、内分泌治疗、靶向治疗、免疫治疗的定义；不是人人都要化疗；多基因检测；内分泌治疗和更年期的激素治疗不同；免疫治疗只用于三阴性 | NCI，Breast Cancer Treatment；Breast Cancer Surgery；Triple-Negative Breast Cancer Treatment（保乳手术和乳房切除术的定义）；各种治疗的单独页面 |
| 你可能会听到的药名 | 化疗 12 种，内分泌治疗 7 种，靶向治疗 14 种，免疫治疗 1 种 | NCI 四个治疗页面的药名清单，逐个在原文里查到 |
| 各期一般怎么治 | 0 期；I 到 III 期（早期和局部晚期分开）；IV 期；复发 | NCI，Breast Cancer Treatment by Stage；Ductal Carcinoma in Situ (DCIS)；Metastatic Breast Cancer；Stages of Breast Cancer（"Recurrent breast cancer"） |
| 临床试验 | 治疗类的临床试验测试新的治疗，或现有治疗的新用法 | NCI，Metastatic Breast Cancer |
| 副作用 | 内分泌治疗的副作用可以通过换药或调整剂量减轻，先和医生商量；某些抗抑郁药会让他莫昔芬效果变差，用药前把所有在用的药告诉医生 | NCI，Hormone Therapy for Breast Cancer |
| 现在能做的一件事 | 5 个问题 | NCI，Questions to Ask Your Doctor about Treatment，原话照搬 |

## 新加坡补充：对得上的

| 段落 | 我们写的（摘要） | 原文依据 |
|---|---|---|
| 有多常见 | 女性最常见的癌；2019–2023 年 13,935 人确诊，占女性癌症的 29.9%；75 岁前得病的风险约 1/12 | 年报 2023，表 1.1.2 和第 1.1 节正文："13,935 females … with a LTR of 8.6% (1 in 12) by age 75" |
| 有多常见 | 四分之三以上在早期（I、II 期）发现 | 年报 2023，第 3 章要点："More than 75% of breast cancers were diagnosed at early stages"；表 3.2.2：2019–2023 年 I 期 56.3%、II 期 20.3% |
| 按分期 | I 期 100.1%，II 期 89.5%，III 期 73.3%，IV 期 27.0% | 专刊附录 E2，见下面「已摘录」；专刊第 9.7 节正文写了同样的四个数字 |
| 所有分期合在一起 | 84.2% | 年报 2023，表 2.3.2 |
| 是不是在变好 · 表格 | 6 个时期的 5 年生存率 | 年报 2023，表 3.1.2，乳腺癌各行最后一列（ASRS） |
| 是不是在变好 | 最可能来自筛查计划和辅助治疗；发现得早会让数字好看；死亡率 14.2 → 11.7 | 专刊第 9.7 节、第 7.5 节；年报 2023 第 3 章 |
| 关于这些数字 | 相对生存率的定义；只算浸润性癌；时期法；AJCC 第 6 版（2003–2009）和第 7 版（2010–2017）；2018 年起用第 8 版，和前两版不能比；年龄标准化 | 专刊第 4 章；年报 2023 的统计方法和第 3 章脚注 7："AJCC 8 is based on prognostic staging and is therefore not comparable to the AJCC 6 & 7 systems" |

## 美国补充：对得上的

| 段落 | 我们写的（摘要） | 原文依据 |
|---|---|---|
| 有多常见 | 最常见的癌症之一；估计 2026 年女性新确诊 321,910 例；中年和老年女性最常见；确诊年龄中位数 64 岁；64% 发现时还只在乳房里 | SEER，Female Breast Cancer — Cancer Stat Facts |
| 按分期 · 表格 | 局限 64%、100.0%；区域 27%、87.5%；远处 6%、33.8%；不明 2%、70.6%（2016–2022 年） | SEER，"Percent of Cases & 5-Year Relative Survival by Stage at Diagnosis"；三档的解释出自 NCI，Breast Cancer Prognosis and Survival Rates |
| 按分型 · 表格 | 四种分型，各 4 个数字，共 16 个 | NCI，Breast Cancer Prognosis and Survival Rates（写明数字来自 SEER，2016–2022 年） |
| 所有分期合在一起 | 91.9% | SEER；NCI 的页面写了同一个数字 |
| 是不是在变好 · 表格 | 1975、1985、1995、2005、2015、2018 年的 5 年相对生存率 | SEER 页面里「View Data Table」的数据表，"5-Year Relative Survival — SEER 8" 的 Observed 一列，四舍五入到一位小数 |
| 是不是在变好 | 死亡率 1989 年约 33，2024 年约 19；2015–2024 年平均每年降 1.2% | 同一张数据表的 "Death Rate — U.S." Observed 一列；正文 "falling on average 1.2% each year over 2015–2024" |
| 关于这些数字 | 相对生存率的定义；SEER 21（不含伊利诺伊州）；历年的数字来自 SEER 8；2026 年的估计数是美国癌症协会推算的；不能预测个人 | SEER 页面的说明文字 |

## 核对了多少

- 用程序在下载的原文里逐句查了 **255 个关键说法、数字和药名**（把空格、换行、引号和连字符统一以后再比对），全部找到。其中 NCI 的乳腺癌页面 191 条，NCI 的两份提问清单和 Understanding Cancer Prognosis 12 条，SEER 20 条，新加坡年报 21 条，新加坡专刊正文 11 条。
- 美国历年数字 **8 个**（6 个年份的生存率、死亡率的最高值和最新值），直接从 SEER 页面的 HTML 表格里读出来比对，全部一致。
- 新加坡按分期的 **4 个数字**，先把页面转正、截图，对着原表读；再在文字层里查对应的可信区间，每个恰好出现一次，旁边就是读到的数字。
- 合计 **267 条**。
- 英文版和中文版的数字用程序互相比对过：除了「每 10 万人」「十分之九」这类说法不同以外，没有差别。
- 新加坡年报是两栏排版，按版面提取文字时，左右两栏的句子会混在一起；所以正文句子改用按阅读顺序提取的文字来查，表格仍然用按版面提取的文字。

## 请审核者确认的地方

**生存数据的说法**

1. **「发现时还只在乳房里，5 年后几乎所有人都还活着，新加坡和美国都是」**：新加坡用的是 I 期（100.1%），美国用的是 SEER 的「局限期」（100.0%），两者不完全相同。NCI 对 I 期的描述里，也包括「乳房附近的淋巴结里可能有癌」的情况。
2. **「扩散到附近的淋巴结，5 年后大多数人还活着」**：依据是美国区域期 87.5%，新加坡 II 期 89.5%、III 期 73.3%。「大多数」是我们的说法。
3. **「机会低得多」**（远处转移）：美国 33.8%，新加坡 27.0%。主页面的「简单地说」里没有写数字，数字在地区补充里。
4. **100.1% 和 100.0% 的解释**：我们写的是「不是说没有人去世，而是 5 年后还活着的可能性和没得癌的同龄女性一样」。这是根据相对生存率的定义写的，原文没有这句话。
5. **「十分之九」「十分之七」「四分之一」「三分之一」「每 100 人中 84 人」**等，都是四舍五入的说法。
6. **美国历年数字里的「年份」**：SEER 页面只写了「5-Year Relative Survival Percent from 1975–2018」，没有在这一页上写明是「确诊年份」。我们在页面上只写「1975 年」「2018 年」，没有写「1975 年确诊的人」。请确认这样写是否妥当。
7. **「所以登记机构还会看死亡率」**：依据是新加坡专刊第 7.5 节（生存率的趋势要和发病率、死亡率的趋势合起来看）。把它用在美国的数字上，是我们的做法。新加坡的乳腺癌发病率同期一直在升（年龄标准化发病率从 1968–1972 年的 20.1 升到 2019–2023 年的 78.7），页面上没有写这一点，请考虑要不要加。
8. **新加坡 2013–2017 年的所有分期生存率**：年报 2023 是 80.7%，50 周年专刊是 80.6%（年报的数据更新）。我们统一用年报的数字。
9. **新加坡按分期的数字是不是年龄标准化的**：附录 E2 的那一行写的是「All ages」，没有注明做过年龄标准化；专刊第 9.7 节正文把同样的四个数字叫作「five-year ASRS」。页面上两种说法都照实写了。
10. **新加坡按分期的数字用的是旧分期（AJCC 第 6、7 版，按解剖范围）**，NCI 现在讲的是结合分级和生物标志物的预后分期（第 8 版）。年报的脚注说两者不能比。页面上提醒了读者「医生今天告诉你的分期，可能和表里的对不上」。「新分期把分级、激素受体和 HER2 算进去」这句解释来自 NCI，不是登记处的原话。请确认这个提醒是否恰当。
11. **「只统计浸润性乳腺癌，0 期不算」**：年报写的是发病数不含原位癌，生存分析的对象是「恶性肿瘤」；专刊第 9.7 节通篇说的是「invasive breast cancer」。生存分析里不含原位癌，是我们据此推断的。
12. **美国三档和 I 到 IV 期的大致对应**（局限 ≈ I 期和一部分 II 期；区域 ≈ 大部分 II 期和 III 期；远处 = IV 期）：是我们根据 NCI 的分期表和 SEER 的定义归纳的，两家都没有给出这样的对应表。SEER 只说局限期「有时被称为 1 期」。而且 SEER 的三档只看扩散范围，NCI 的分期还看分级和生物标志物，所以只能说是大致对应。
13. **「一半的人确诊时在 64 岁或以上」**：是把「确诊年龄中位数 64 岁」换了个说法。
14. **新加坡「手术以外的药物治疗用得更普遍了」**：原文是「the systemic use of adjuvant therapies」。辅助治疗不只是药，请确认这样说是否准确。

**医学内容**

15. **分期表**是把 NCI 每一期开头的那句话简化的。0 期我们写「最常见的是导管原位癌」，原文是「such as ductal carcinoma in situ」。NCI 在不同页面上对导管原位癌的说法不完全一样：有的写「非浸润性乳腺癌」「0 期乳腺癌」，有的写「它不是癌，但可能发展成浸润性癌」。
16. **「所以两个一样大的肿瘤，分期可能不一样」**：是我们根据 NCI 的分期表推出来的（同样的 TNM，分级和生物标志物不同，分期就不同），原文没有这句话。
17. **「1 级的细胞最接近正常细胞，3 级的最不正常」**：是对 NCI 分级说明的简化。原文的 1 到 3 分是三项特征各自的评分，加起来再分成 G1 到 G3。
18. **「男性乳腺癌的治疗通常和女性一样，所以这一页的大部分内容对男性也适用」**：后半句是我们加的。NCI 还写了：男性更常做乳房切除术而不是保乳手术；男性乳腺癌几乎都是激素受体阳性；男性的 5 年生存率比女性略低，可能是因为发现得更晚。这几点页面上没有写。
19. **NCI 男性乳腺癌页面给了三个生存率**（局限 97.6%、区域 84.8%、转移 35.2%），但没有写是哪些年的数据，所以没有用。
20. **三阴性「很多乳腺癌药物针对的靶点它都没有」**：原文是「does not have targets that are typically used to treat other types of breast cancer」。
21. **「怎么治」的开头**把 NCI 列的几个因素合成了一句话。
22. **「治疗能做什么」的五条**，是我们按用途把 NCI 几个页面的内容重新归纳的。
23. **「一种治疗能帮上多大的忙，要看具体情况」**是我们的说法。
24. **内分泌治疗的好处**：NCI 的原话是「用满 5 年或更久，可以大大降低新发乳腺癌、乳腺癌复发和死于乳腺癌的风险」，没有给具体数字。具体能降低多少，要等药物条目（比如他莫昔芬）再写。
25. **「下面是 NCI 列出的选择，你所在国家的医生也可能按当地的指南来定」**是我们加的提醒：NCI 写的是美国的做法。
26. **各期治疗里「还要加哪些治疗，看癌的情况」这个小标题**是我们加的，下面五条的内容出自 NCI。
27. **复发**：只写了「可能在哪里复发、要重新检查和分期、怎么治要看复发在哪里」。最后半句是我们的概括；NCI 把复发的治疗放在另一个页面（Breast Cancer Recurrence），这次没有用。
28. **副作用**只挑了内分泌治疗的两条提醒。各种治疗常见的副作用（比如化疗的疲乏、脱发、口腔溃疡、恶心；放疗的皮肤变化；内分泌治疗的潮热、盗汗）页面上没有写，等副作用的页面。
29. **免疫治疗「只用于三阴性乳腺癌」**、**帕博利珠单抗是唯一获批用于乳腺癌的免疫治疗药**：这是 NCI 的说法，反映的是美国的批准情况。
30. **炎性乳腺癌、妊娠期乳腺癌、乳房佩吉特病**等特殊类型，NCI 有单独的页面，这次没有写。

**药名**

31. **药名只列了一部分。** NCI 还列了：脂质体多柔比星、伊沙匹隆（ixabepilone）、白蛋白结合型紫杉醇、托瑞米芬（toremifene）、camizestrant、elacestrant、vepdegestrant、margetuximab、alpelisib、capivasertib、gedatolisib、inavolisib、datopotamab deruxtecan，以及曲妥珠单抗的皮下注射剂型。
32. **三个药名是从链接里补全的。** NCI 靶向治疗页面的正文只显示「ado-trastuzumab」「trastuzumab」「sacituzumab」，全名（ado-trastuzumab emtansine、fam-trastuzumab deruxtecan、sacituzumab govitecan）来自它们链接到的药物页面网址；「trastuzumab deruxtecan」和「sacituzumab govitecan」在 NCI 的正文里别处也出现过。
33. **NCI 把帕博利珠单抗同时列在「靶向治疗」（三阴性）和「免疫治疗」两个页面里。** 我们只放在免疫治疗下面。
34. **依维莫司**放在「激素受体阳性、通常和内分泌治疗一起用」这一组里，是照 NCI 的分组。
35. **中文药名**（共 34 个）是我们按通用名写的，下载的原文里没有中文名，请药师逐个确认，特别是：艾立布林、恩美曲妥珠单抗、德曲妥珠单抗、图卡替尼、哌柏西利、瑞波西利、他拉唑帕利、戈沙妥珠单抗。
36. **中文术语**请确认：保乳手术（肿块切除术）、乳房切除术、前哨淋巴结活检、导管原位癌、内分泌治疗（激素治疗）、局部晚期、基因表达检测和多基因检测、姑息治疗（舒缓治疗）。

## 已摘录：新加坡女性乳腺癌按分期的 5 年生存率

来源：新加坡保健促进局，[新加坡癌症登记 50 周年专刊 · 附录](https://www.nrdo.gov.sg/publications/singapore-cancer-registry-50th-anniversary-monograph-appendices/)（专刊的第二本），附录 E2「Relative and observed survival by period, site, and age group for females, 2003–2017」，「Female breast」一栏、「All ages」那一行。括号里是 95% 可信区间。

| 分期 | 2008–2012 年，5 年相对生存率 | 2013–2017 年，5 年相对生存率 | 2013–2017 年，5 年实际生存率 | 附录 PDF 第几页 |
|---|---|---|---|---|
| I 期 | 99.9%（98.5–101.2） | 100.1%（98.9–101.2） | 90.7%（89.6–91.7） | 第 254 页 |
| II 期 | 92.2%（90.6–93.8） | 89.5%（88.0–90.9） | 80.5%（79.2–81.8） | 第 255 页 |
| III 期 | 67.5%（64.5–70.3） | 73.3%（70.8–75.8） | 66.2%（63.9–68.4） | 第 256 页 |
| IV 期 | 21.6%（18.3–25.1） | 27.0%（23.9–30.3） | 24.6%（21.7–27.5） | 第 257 页 |

- 页面上只用了 2013–2017 年的相对生存率这一列。表里的 12 个数字都既对过截图，也对过文字层。
- I 期的相对生存率超过 100%，实际生存率是 90.7%：5 年里有人去世，但去世的比例和同龄的普通女性差不多。
- 2003–2007 年那一栏只有 1 年和 3 年的数字，没有 5 年的。

### 统计口径

- **相对生存率**：病人实际的生存情况，除以同性别、同年龄、同一年份的普通人群预期的生存情况（Ederer II 法）。所以数字可能超过 100%。
- **时期法**：「2013–2017」指这几年随访期里的生存情况，不是这几年确诊的那批人。
- **分期标准**：2003–2009 年确诊的按 AJCC 癌症分期手册第 6 版，2010–2017 年确诊的按第 7 版。
- **年报 2023 的分期分布**从 2018 年起改用第 8 版（预后分期）：2019–2023 年 I 期 56.3%、II 期 20.3%、III 期 12.6%、IV 期 10.8%；而 2013–2017 年（第 7 版）是 33.6%、39.0%、16.8%、10.7%。I 期的比例一下子高了很多，主要是分期方法变了，这也说明两套分期不能直接比。

### 怎么核对的

- 附录的表格是横着印的，文字层的顺序是乱的。所以先把每一页转正、截图，对着原表读数。
- 再在每一页的文字层里查每个数字连同它的可信区间：每个都恰好出现一次。上表 12 个全部对上。
- 和专刊第 9.7 节正文里写的四个数字（100.1%、89.5%、73.3%、27.0%）也一致。

## 其他已有的数据（没有用到页面上）

- **新加坡 2013–2017 年浸润性乳腺癌的分期分布**（专刊表 9.7.3）：2017 年 I 期 33.9%、II 期 39.1%、III 期 15.5%、IV 期 11.6%。
- **新加坡乳腺癌的死亡人数**：2019–2023 年 2,426 人，占女性癌症死亡的 17.9%，是女性癌症死亡的第一位（年报 2023，表 1.1.2）。
- **新加坡确诊后 1 到 5 年的生存率**（年报 2023，表 2.3.2）：95.3%、92.4%、89.3%、86.2%、84.2%。
- **美国**：估计 2026 年有 42,140 人死于女性乳腺癌；死亡率按族裔差别很大（每 10 万人：非西班牙裔黑人女性 25.9，全部女性 18.9，2020–2024 年）；新发病例的比率 2014–2023 年平均每年上升 0.7%。
- **NCI 的其他数字**：确诊早期乳腺癌的女性里，约 20% 到 30% 最终会发生转移；美国新确诊的女性里，5% 到 6% 一发现就是 IV 期；导管原位癌确诊 5 年后，98% 以上的人还活着。

## 还没做

- **交叉核对**：关键说法目前只有 NCI 一家来源；生存数字各只有一家官方来源（美国 SEER，新加坡癌症登记）。新加坡国立大学癌症中心（NCIS）公布的单院数字这次没有查。
- **专业审核**：还没有医生或药师看过。
- **数字偏旧**：新加坡按分期的数字是 2013–2017 年的，用的还是旧分期。可以考虑向国家疾病登记处要按第 8 版分期的新数据。
- **新加坡按分型（激素受体、HER2）的生存率**：登记处的公开报告里没有找到。
- **治疗效果的具体数字**：NCI 的这组页面没有给，可以从 PDQ 专业版或以后的药物条目里找。
- **这一页其余部分**：治疗前的检查和分期怎么定、常用的药、治疗后怎么复查、诊疗指南，还没写。NCI 已有可用的页面（How Breast Cancer Is Diagnosed，2025-12-02 发布）。
- **费用和报销**：这次没有写。
