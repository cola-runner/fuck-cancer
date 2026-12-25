# 核对记录：肝癌

> 对象：`en.md`（英文主版本，2026-12-25 草稿）、`zh-Hans.md`、`regions/SG.md`、`regions/SG.zh-Hans.md`、`regions/US.md`、`regions/US.zh-Hans.md`
>
> 做法：每一句话都找到原文依据；找不到的不写；我们自己归纳、合并或加上的说明，单独列在「请审核者确认的地方」。
>
> 原文都是 2026-12-25 下载、读过的，放在仓库外的临时目录里，没有进仓库。NCI 肝癌的几页是 2024-05-15 更新的，治疗页是 2025-05-08，给医生看的 PDQ 是 2025-04-17。
>
> **这些页面还没有经过医生或药师审核。**

## 核对了多少

- **117 条**说法（主页 87 条，其中 1 条是「为什么没写」；新加坡 20 条；美国 9 条），拆成 **427 处**原文片段，用程序在原文里逐处查，**全部找到**。做法：把原文和要查的片段都转成小写，去掉引号，把字母、数字、小数点和百分号以外的字符统一成一个空格，再比对。查三种东西：一句话是否出现；一行表格里的几个数是否按顺序挨在一起；某个词是否恰好出现 N 次（N 为 0 就是「清单里没有」）。
- **新加坡按分期的生存率 9 个数**（男性 I 到 IV 期、女性 I 到 III 期的 5 年数字，女性 IV 期的 3 年和 1 年数字）：附录 E 的表是横排的。先把那一页转成 300 dpi 的图，转正，放大，读「All ages」那一行、2013–2017 那一栏；再到同一页的文字层里查可信区间，每个区间在那一页**恰好出现一次**，紧挨在它前面的就是读到的数字。页面标题里的性别和分期也用程序核过。
- 第一轮程序报了 12 处没找到，逐处看过，都是我写的匹配式太紧（比如两个词之间隔的字数超过了我给的上限），不是页面写错。改了匹配式，没有改页面。
- 核对过程中发现并改掉的页面问题有两处，见下面第 14、27 条。
- 三个英文页面正文里的每一个数字，都能在上面的核对项里找到，或者是下面「取整」一节列出的取整结果。
- 中文版和英文版的数字用程序比过：所有带小数的数、所有四位以上的数都一致；有出入的只是写法（中文写「5 年」「每 10 万人」「二十分之一」，英文写 five-year、per 100,000、1 in 20）。两种语言的标题数、表格行数、列表条数、折叠块数、来源行数都相同。
- 六个内容文件的 YAML 都能解析；`<details>`、`</details>`、`<summary>` 成对；相对链接指向的文件都存在；页内链接（`#numbers`、`#the-medicines`、`#looking-after-the-liver-itself`，中文版是 `#数字`、`#常用的药`、`#也要照顾好肝本身`）都能对上标题。英文页里的 20 个药名在中文页里都以英文通用名出现。

## 主版本：对得上的

「HP」指 NCI 的 Primary Liver Cancer Treatment（PDQ®）医生版。「AASLD」指美国肝病研究学会 2023 年的肝细胞癌诊疗指导意见（只引用事实，用自己的话写，没有照抄）。

| 段落 | 我们写的（摘要） | 原文依据 |
|---|---|---|
| 开头 | 原发性肝癌是从肝里长出来的；肝的位置和三项功能 | NCI，What Is Liver Cancer?：定义一句和「main functions of the liver」三条 |
| 开头 | 从别处扩散到肝的癌不是原发性肝癌；仍按原来的癌命名和治疗；肠癌、肺癌会扩散到肝 | What Is Liver Cancer?："is not primary liver cancer"；NCI，Metastatic Cancer："has the same name as the primary cancer"，以及常见转移部位表里结肠癌、肺癌两行都有 liver |
| 开头 | 成人原发性肝癌大多是肝细胞癌；另一种主要类型是胆管癌；儿童治法不同 | What Is Liver Cancer?，「Types of liver cancer」；NCI，Liver and Bile Duct Cancer（胆管是管子） |
| 开头 | 肝细胞癌通常发生在已有长期肝病的人身上 | NCI，Liver Cancer Causes, Risk Factors, and Prevention："typically develops in people with chronic (long-lasting) liver disease caused by hepatitis virus infection or cirrhosis" |
| 还能活多久 · 开头 | 想知道多少由你决定；最了解你病情的医生最能说明 | NCI，Understanding Cancer Prognosis |
| 简单地说 | 美国约 22/100；新加坡男性约 28/100；两个数字都含肝内胆管癌 | SEER：21.9%（2016–2022，SEER 21 不含伊利诺伊州）；新加坡年报 2023 表 2.3.1：27.8%（2019–2023）；年报附录 1：「Liver & intrahepatic bile ducts C22」归为 Liver |
| 简单地说 | 新加坡 I 期约三分之二 | 专刊附录 E：男性 66.1%、女性 65.6%（2013–2017） |
| 简单地说 | 手术、移植、消融给一部分早期病人治好的机会 | HP："associated with long-term survival, including surgical resection, liver transplant, and ablation"；"may benefit from curative therapies" |
| 简单地说 | 只有约 10 到 23/100 可能做得了以治好为目标的手术 | HP，「Prognosis」："only 10% to 23% of patients with HCC may be surgical candidates for curative-intent treatment" |
| 简单地说 | 已远处扩散的，5 年后还活着的不到 1/20 | SEER：远处 3.6%；专刊附录 E：男性 IV 期 2.8% |
| 简单地说 | 栓塞、靶向、免疫治疗治不好但能延长生存；放疗可能减轻疼痛 | HP："noncurative treatments for HCC that improve survival"；"Palliative radiation therapy improved pain response in a randomized trial" |
| 生存率在变好吗 | 新加坡男性 1973–77 不到 1/100，2003–07 约 14/100，2019–23 约 28/100 | 年报 2023 表 3.1.1 肝癌男性各行：0.2%、13.7%、27.8% |
| 生存率在变好吗 | 新加坡女性 1993–97 约 3/100，2013–17 约 23/100 | 专刊 9.4 节："from 2.9% to 22.6% for females" |
| 生存率在变好吗 | 美国 1975 约 3/100，2000 约 12/100，2018 约 23/100；2014 年起在 22 到 27 之间波动 | SEER「Trends in Rates」数据表（SEER 8 实际观察值）：2.63%、11.79%、22.81%；2014–2018：23.95、27.34、22.38、25.15、22.81 |
| 生存率在变好吗 | 男性 I、II 期发现的比例从约 24/100 升到约 45/100 | 年报 2023 第 3.2 节原文：23.8%（2003–2007）到 44.6%（2013–2017）；和表 3.2.1 各期相加一致 |
| 生存率在变好吗 | 发现得早本身会让生存时间看起来更长 | 专刊 7.5 节（lead-time bias） |
| 生存率在变好吗 | 数字说的是几年前确诊的人 | Understanding Cancer Prognosis："it takes years to see the benefit of new treatments" |
| 生存率在变好吗 | 新加坡男性十种最常见的癌里，只有肺癌、胰腺癌更低 | 年报 2023 图 2.2.1：肝 27.8、肺 24.2、胰腺 12.9，其余七种都更高 |
| 生存率在变好吗 | 索拉非尼多年是标准；2018 年以来两种联合用药在研究里比它活得更久 | HP，「First-line systemic therapy」："Historically, sorafenib … has been the standard of care"；"Since 2018, additional drugs and drug combinations, including atezolizumab-bevacizumab and durvalumab-tremelimumab, have resulted in improved OS" |
| 分期 | 有好几套方法；BCLC 用得广；看哪四样；五期的名称 | NCI，Liver Cancer Stages，原文列表 |
| 分期 · BCLC 表 | 0、A 期可能做以治好为目标的治疗；B 期 TACE 或用药；C 期用药；D 期支持治疗 | HP，「BCLC Staging System」三条；AASLD："Patients with BCLC Stage B HCC should be treated with transarterial chemoembolization"；全身用药用于 BCLC C 期和部分 B 期（合并写的，见下面第 2 条） |
| 分期 | Child-Pugh A、B、C；手术要留够肝 | HP："Functional hepatic reserve based on the Child-Pugh score"；"intact liver function (Child-Pugh class A)"；"impaired liver function (Child-Pugh class B and class C)"；"resected only if enough liver parenchyma can be spared" |
| 分期 | NCI 的四个分组：局限期、局部晚期、转移性、复发 | Liver Cancer Stages，原文四条（只用了定义，没用字母对应，见下面第 1 条） |
| 分期 | AJCC、SEER 是另外的方法，不能完全对应 | HP："Clinical use of TNM staging is limited because liver function is not considered"；SEER 页面；专刊第 4 章 |
| 还有哪些因素 | 分期、肝功能、整体状况（含肝硬化）；能切除或移植的生存最好；对治疗的反应 | NCI，Liver Cancer Diagnosis，「What affects liver cancer prognosis?」；HP："Best survivals are achieved when…"；Understanding Cancer Prognosis |
| 现在能做的一件事 | 三个问题 | NCI，Questions to Ask about Your Diagnosis（后两个问题是我们加的） |
| 检查 | 体检和问病史；AFP；CT、磁共振三期扫描；超声；活检；PET | Liver Cancer Diagnosis，各条原文 |
| 检查 · AFP | 不单凭它诊断；可用来看疗效和复发 | MedlinePlus，AFP Tumor Marker Test；HP："if the AFP level is high, it can be used to monitor for recurrence" |
| 检查 · 肝功能 | 白蛋白、胆红素、肝酶、凝血时间；能看出肝的功能 | MedlinePlus，Liver Function Tests |
| 检查 · 乙肝丙肝 | 查现在或以前有没有感染；是肝癌最主要的病因；常常没有症状；NCI 的诊断检查里没列 | MedlinePlus，Hepatitis Testing、Hepatitis B、Hepatitis C；NCI Causes："leading cause of liver cancer in Asia and Africa"（乙肝）、"in North America, Europe, and Japan"（丙肝）；NCI 诊断页里「hepatitis」只在 AFP 一条出现一次 |
| 检查 · 活检 | 不一定要做；有危险因素、影像典型时可凭影像确诊；影像不清楚时可能要做 | Liver Cancer Diagnosis："A biopsy is not always needed"；HP，「Diagnostic imaging」「Liver biopsy」 |
| 检查 · 扩散 | 除最早期外做胸部 CT；不建议常规 PET | AASLD："Patients with HCC beyond BCLC Stage 0 should undergo noncontrast CT of the chest"；"AASLD advises against routine use of PET scan and bone scan for staging" |
| 检查 · 给家里人 | 乙肝怎么传播、谁风险高、可能几十年没症状、有疫苗 | MedlinePlus，Hepatitis B；NCI Causes："passed from mother to child during childbirth" |
| 检查 · 多个专科 | 选择复杂；常由多学科团队评估；应这样讨论和治疗 | HP，「Treatment Option Overview」；AASLD："should be discussed and managed in a multidisciplinary care setting" |
| 检查 · 第二意见 | 很常见；大多数医生欢迎；让原来的医生参与 | NCI，Finding Cancer Care，「Getting a Second Opinion」 |
| 怎么治 · 开头 | 没有人人适用的方案；看肿瘤、肝功能、整体状况 | HP："There is no agreement on a single treatment strategy" 和其下三条 |
| 治疗能做什么 | 移植同时治了肝硬化，但供肝少；等移植时做别的治疗；TACE、索拉非尼用于减轻症状；小于 1 厘米先观察 | HP："has the benefit of treating the underlying cirrhosis, but the scarcity of organ donors limits…"；NCI，Liver Cancer Treatment |
| 主要的治疗方式 | 观察、手术、移植、消融四种、栓塞和 TACE、靶向、免疫、放疗 | Liver Cancer Treatment，「Types of treatment」各小节 |
| 主要的治疗方式 | 全身化疗不在 NCI 的清单里；没有证据表明能延长晚期病人的生存 | HP，「Systemic chemotherapy」原文一句；NCI 治疗页全文没有 chemotherapy 这个词（只有 chemoembolization） |
| 各期一般怎么治 | 三组的标准选择 | Liver Cancer Treatment 末尾三节的列表 |
| 各期一般怎么治 | 手术和移植效果最好、通常先考虑；射频消融对小于 3 厘米的最好 | HP："Resection and transplant achieve the best outcomes in well-selected candidates"；"RFA achieves best results in patients with tumors smaller than 3 cm" |
| 也要照顾好肝本身 | 乙肝有些人要吃抗病毒药；丙肝多数能治好；肝硬化治住病因；常见病因 | MedlinePlus，Hepatitis B、Hepatitis C、Cirrhosis；NCI Causes："Chronic alcoholism and chronic hepatitis infections are common causes of cirrhosis" |
| 也要照顾好肝本身 | 符合条件的都应抗病毒；治好丙肝不增加复发、生存更好 | AASLD 两句原文（"Antivirals should be given in all patients who meet criteria…"；"does not increase risk of HCC recurrence and improves survival"） |
| 也要照顾好肝本身 | 世卫清单里有恩替卡韦、富马酸替诺福韦二吡呋酯、达拉他韦加索磷布韦 | 世卫清单 6.4.4.1、6.4.4.2.1 |
| 现在能做的一件事（治疗） | 五个问题 | NCI，Questions to Ask about Your Treatment |
| 常用的药 · 表 | 九行药和「什么时候用」 | NCI 治疗页的靶向、免疫两张清单；HP「Treatment Options for Locally Advanced or Metastatic Primary Liver Cancer」的一线、二线清单 |
| 常用的药 · 表 | 雷莫西尤单抗只用于 AFP ≥ 400 ng/mL | HP 原文一句 |
| 常用的药 | 多在 Child-Pugh A 的人身上研究；肝功能差时资料少；有的口服有的静脉 | HP："There are limited data on treatment options for patients with decompensated liver function"；各项研究的入组条件和给药方式 |
| 世卫清单 | 八种药清单里没有；没有肝癌或肝细胞癌条目；贝伐珠单抗只在 21.6（眼科）；帕博利珠单抗列于四种癌；阿替利珠单抗、纳武利尤单抗只作为替代药；乙肝疫苗在 19.3 | 世卫清单第 24 版全文检索：八个药名各 0 次；hepatocellular、liver cancer、hepatoma 各 0 次；bevacizumab 2 次（21.6 节和索引）；atezolizumab、nivolumab 各 1 次（都在帕博利珠单抗的「Therapeutic alternatives」下） |
| 研究里看到了什么 | 四项研究的人数和中位生存期 | HP：SHARP 602 人，10.7 对 7.9 个月；IMbrave150 501 人，19.2 对 13.4 个月；HIMALAYA 16.43 对 13.77 个月；仑伐替尼 954 人，13.6 对 12.3 个月，达到非劣效 |
| 研究里看到了什么 | 两项联合用药研究里每组约一半或更多的人有严重副作用 | HP：3 级及以上治疗相关不良事件 63% 对 57%；50.5% 对 52.4% |
| 其他药名 | 阿替利珠单抗加卡博替尼没有活得更久；TACE 用多柔比星或顺铂；12 个美国商品名；futibatinib、pemigatinib | HP（COSMIC-312："the OS was similar"；"generally doxorubicin or cisplatin"）；NCI，Drugs Approved for Liver Cancer |
| 复查 | 手术后 5 年内约 50 到 70/100 复发，头一年最高；最常在肝里；复发后有时可再治 | AASLD："approaching 50%–70% at 5 years, with the highest risk in the first year"；HP："Intrahepatic recurrence is the most common pattern of failure"；HP 复发一节的四种选择 |
| 复查 · 表 | 手术后、移植后、TACE 后、放疗后的影像安排；更密没有证据 | AASLD 相应各句（见程序 M79–M81） |
| 复查 | 一般头 2 到 3 年每 3 到 4 个月复诊，以后每年一两次 | NCI，Follow-Up Medical Care |
| 随访计划 | 应该拿到随访计划；新症状要告诉医生，不一定是复发 | Follow-Up Medical Care |
| 随访计划 | 八条症状 | What Is Liver Cancer?，「Signs and symptoms」（原文 12 条里取了 9 条，合成 8 条，见下面第 22 条） |
| 随访计划 | 肝硬化的人食管、胃的静脉变粗，会突然出血 | MedlinePlus，Cirrhosis |
| 自己能做的 | 戒烟、少喝酒、饮食均衡、保持活动；锻炼前先问医生 | Follow-Up Medical Care，「Some general tips for all cancer survivors」 |
| 现在能做的一件事（复查） | 三个问题 | Follow-Up Medical Care，「Common Questions after Treatment Ends」 |

## 新加坡补充：对得上的

| 段落 | 我们写的（摘要） | 原文依据 |
|---|---|---|
| 有多常见 | 男性第五常见，3,148 人；男性癌症死亡第三位 2,039 人，女性第五位 815 人 | 年报 2023 表 1.1.2 |
| 有多常见 | 女性不在最常见的十种里 | 表 1.1.2 女性发病一栏十行里没有 Liver（整段按顺序核过） |
| 有多常见 | 2013–2017 年女性 992 人 | 专刊表 9.4.1(b) |
| 发现时是第几期 | 男性 2019–2023：36.0、15.5、24.1、24.4 | 年报 2023 表 3.2.1；3.2 节原文「liver (51.5%)」为早期合计 |
| 按分期的生存率 | 七个 5 年数字，一个 3 年数字 | 专刊附录 E1、E2，见下面「已摘录」 |
| 所有分期合在一起 | 男性 27.8%；女性 22.6%（2013–2017） | 年报表 2.3.1；专刊 9.4 节 |
| 生存率在上升吗 | 男性 0.2、0.8、3.6、13.7、25.9、27.8；1973–1987 都不到 1% | 年报表 3.1.1（1978–1982 是 0.5%） |
| 生存率在上升吗 | 发病率 28.8 降到 16.1；死亡率 27.4 降到 10.2 | 年报表 3.1.1 的 ASIR、ASMR 两栏 |
| 生存率在上升吗 | 发病下降部分归因于乙肝控制；1987 年起新生儿接种 | 专刊 9.4 节原文两句 |
| 生存率在上升吗 | 早期比例 23.8% 到 44.6%；登记处对解读趋势的提醒 | 年报 3.2 节；专刊 7.5 节 |
| 关于这些数字 | 相对生存率；Period 方法；AJCC 第 6、7、8 版；15 岁及以上 | 年报方法部分和脚注 7；专刊第 4 章 |

## 美国补充：对得上的

| 段落 | 我们写的（摘要） | 原文依据 |
|---|---|---|
| 有多常见 | 比较少见，占新发病例 2.0%；2026 年估计 42,340 人确诊、30,980 人去世；65–74 岁最多；男性更常见；癌症死亡第六位 | SEER 页面原文 |
| 发现时、按分期 | 局限 45%／37.4%；区域 23%／13.4%；远处 21%／3.6%；不明 10%／11.6%；合计 21.9% | SEER「Survival by Stage」表；正文「44.7% are diagnosed at the local stage」 |
| 这三档怎么对应 | SEER 的「局限」不等于 NCI 治疗分组里的「局限期」 | SEER 的定义；NCI Liver Cancer Stages；HP："only 5% to 10% … localized disease amenable to resection"（推断部分见下面第 5 条） |
| 生存率在上升吗 | 11 个年份的实际观察值；趋势线 26.71%（2015）、25.21%（2018） | SEER「Trends in Rates」数据表，逐行核过 |
| 生存率在上升吗 | 新发病率 2014–2023 年平均每年降 0.7%；死亡率 2015–2024 年平稳 | SEER 原文 |
| 关于这些数字 | 相对生存率定义；只算原发性肝癌；SEER 21 和 SEER 8；2026 年是估计值 | SEER 页面；SEER，Registry Groupings |

## 取整

页面正文里的「大约」都是下面这样取的整，精确数字在折叠表里。

- 21.9% → 约 22/100；27.8% → 约 28/100；66.1%、65.6% → 约三分之二；45.1%、47.4% → 略少于一半；11.6%、6.5% → 约十分之一或更少；2.8%、3.6% → 不到二十分之一。
- 0.2% → 不到 1/100；13.7% → 约 14/100；2.9% → 约 3/100；22.6% → 约 23/100；23.8% → 约 24/100；44.6% → 约 45/100。
- 美国：2.63% → 约 3/100（美国页写「不到 3/100」）；11.79% → 约 12/100；22.81% → 约 23/100；37.4% → 约 37/100；13.4% → 约 13/100；44.7% → 略少于一半；21% → 约五分之一；2.0% → 约 2/100。
- 16.43、13.77 个月 → 约 16.4、约 13.8 个月。
- 新加坡男性 I、II 期合计 51.5%，III、IV 期合计 48.5% → 各约一半。

## 请审核者确认的地方

下面都是我们归纳、合并、推断或自己加上的内容，或者是原文之间有出入的地方。

**分期**

1. **BCLC 字母和 NCI 分组的对应，没有写。** NCI 给病人看的分期页说：局限期（能手术切除）包括 BCLC 0、A、B；局部晚期是 C；转移性是 D。但 HP 和 AASLD 说 B 期用 TACE、C 期用全身药物（C 期本身包括肝外扩散）、D 期是终末期支持治疗。两种说法对不上，所以页面只分别写了两套说法，没写它们怎么对应。请确认这样处理是否妥当，或者给出正确的对应。
2. BCLC 表里「对治疗通常意味着什么」一栏，是把 HP 的三句话和 AASLD 的两条建议合起来简化的。B 期「或者用药」、C 期「比如用药」来自 AASLD（全身治疗用于 C 期，以及不适合或做过局部治疗后进展的 B 期）。
3. Child-Pugh A 级「功能还好」、B 和 C 级「已经受损」是照 HP 的 intact／impaired 写的。「很多治疗要肝还有足够的功能才安全」是我们的概括，依据是 HP 关于手术、TACE 的几句话。
4. 「有些报告用 AJCC 的 I 到 IV 期」是我们的说法；HP 说 TNM 在肝癌里用得不广。

**数字**

5. 美国页：「按 SEER 的说法算局限的人里，有很多做不了手术」是我们的推断，依据是 HP 的「只有 5% 到 10% 的病人是能切除的局限性病变」，和 SEER 的 45% 局限期相比差得很远。
6. 「大约从 2014 年起……没有明显上升」是我们读 SEER 那张表得出的；SEER 自己的趋势线是 2015 年以后略降。
7. 「美国的数字只算到 2018 年确诊的人，所以还看不出新治疗的效果」是我们的推断。
8. 两地的数字都把肝内胆管癌算在内，不是单独的肝细胞癌数字。我们没有找到单独的官方数字。
9. 新加坡男性 2013–2017 年的 5 年生存率，专刊写 26.1%，2023 年年报写 25.9%。页面用的是年报（较新）。
10. 新加坡女性：2023 年年报没有肝癌的任何女性数字（不在前十）。女性的总体数字只到 2013–2017 年；女性 IV 期的 5 年生存率登记处没有计算（表里是星号），页面给了 3 年数字 2.4%。
11. 没有写按 BCLC 分期的生存数字：读过的原文里没有适合直接给病人看的全国性数字。

**检查**

12. 乙肝、丙肝检查不在 NCI 的肝癌诊断检查清单里，是我们根据病因页和 MedlinePlus 加进清单的，写成了「可以问一问」。
13. 「给家里人」一段是我们加的，内容来自 MedlinePlus 乙肝页。「家里其他人可以问问自己的医生要不要检查」是我们的建议。
14. 乙肝和丙肝「常常没有症状」：初稿写的是「可能几十年都没有症状」，核对时发现 MedlinePlus 只对乙肝说了「几十年」，对丙肝只说「大多数人没有症状」，已改。「给家里人」一段里的「几十年」只说乙肝，保留。
15. PET：NCI 说分期时可能用，AASLD 不建议常规用。两种说法都写了。
16. 胸部 CT：AASLD 的正式建议是「BCLC 0 期以外的都做」；正文另一处说「尤其是肿瘤 ≥ 2 厘米的」。页面按正式建议写。
17. 「没做活检并不就说明漏了什么」是我们的话。

**治疗**

18. 全身化疗：HP 只有一句话说没有证据表明能延长晚期病人的生存。有些地区用的肝动脉灌注化疗（HAIC）、FOLFOX 等，读过的原文里没有，页面也没写。请确认「如果有人建议做这种化疗，可以问一问指望它起什么作用」这句话是否合适。
19. 没有写：放射性栓塞（TARE／Y-90）、肝移植的入选标准（米兰标准）、术后辅助用药。AASLD 2023 年提到了术后辅助用阿替利珠单抗加贝伐珠单抗，但 NCI 的两份资料都没有列辅助用药，我们没有采用。请确认现在的做法。
20. 「治疗能做什么」一节的六项分类是我们归纳的。
21. 「也要照顾好肝本身」一节是我们加的。喝酒方面只写了 NCI 的一般建议（少喝酒）；对有肝硬化的肝癌病人是不是应该写得更明确（比如不喝），请医生定。
22. 「不要等到下一次预约」的症状清单，取自 NCI 的「肝癌的症状和体征」，不是专门讲复发的清单。原文 12 条里没取的 3 条是：右侧肋骨下摸到硬块、恶心呕吐、食欲下降或吃一点就饱。请确认取舍，并补上该写的。
23. **急症没有写。** 呕血、黑便、神志不清这些需要马上就医的情况，读过的原文里没有逐条列出，所以页面只写了「可以问医生出血会有哪些迹象、出现了该怎么办」。请医生补上。
24. 消融以后怎么复查，在 AASLD 里没有找到，页面如实说了。
25. AASLD 是美国的指南，2023 年发表。没有核对它有没有更新，也没有对照欧洲（EASL、ESMO）、美国 NCCN、亚洲各国的指南。新加坡本地用哪一份，请审核者确认。

**药（请药师一起看）**

26. **表里的药没有一种在世卫基本药物清单的肝癌用途里。** 这是全文检索的结果，请药师复核。「在很多国家可能很难拿到或非常贵」和「可以问当地有哪些治疗、能不能参加临床试验」是我们的话，没有具体国家的数据支持。
27. 世卫清单的说明：初稿照结直肠癌页写的是「满足人群最主要的健康需要的药」，核对时在 2025 年清单的 PDF 里找不到这句话，改成了清单自己的说法（核心清单列的是基本医疗体系最少需要的药）。结直肠癌页还在用原来那句，没有动。
28. 表里「最先用的治疗」「前面用的药不管用了以后」对应 HP 的一线、二线。度伐利尤单抗加替西木单抗在 HP 的清单里列在「Doublet immune checkpoint inhibitors」下面，正文说 FDA 2022 年批准。
29. 纳武利尤单抗单药没有写进表：HP 的二线清单里列了它，但正文说这个适应症已在 2021 年撤回。纳武利尤单抗加伊匹木单抗保留。
30. 阿替利珠单抗加卡博替尼：NCI 给病人看的页面列了，HP 里的研究显示总生存期没有差别，所以放在「你可能还会听到的其他药名」里并加了说明。
31. NCI 给病人看的页面把贝伐珠单抗单独列在靶向药里；页面只写了它和阿替利珠单抗合用。
32. 中位生存期的表：数字来自 HP 引用的研究，参加的人几乎都是 Child-Pugh A 级。度伐利尤单抗加替西木单抗那项研究，表里没写人数（全研究 1,171 人，分三组）。
33. 「每一组都有大约一半或更多的人有严重副作用」是把 63%、57%、50.5%、52.4% 合起来说的；「严重」对应 3 级及以上。
34. futibatinib、pemigatinib 以及几种皮下注射剂型在 NCI 的肝癌获批药物清单里，但 NCI 的肝癌治疗页没有提，页面没有收。（这两种药据我们所知用于胆管癌，但读过的原文里没有说明，所以页面没写用途。）
35. 中文药名请药师核对，尤其是替西木单抗（tremelimumab）、富马酸替诺福韦二吡呋酯、达拉他韦、索磷布韦；futibatinib、pemigatinib 没有给中文名。
36. 世卫清单里治乙肝的替诺福韦只写了富马酸替诺福韦二吡呋酯这一种；治丙肝的只举了一个组合为例。
37. 商品名是 NCI 清单里的美国商品名，别的国家可能不同。

**措辞**

38. 我们自己写的问题：「这个癌是从肝里长出来的，还是从别的地方扩散到肝的？」「我的肝功能怎么样？」「能不能用手术、肝移植或消融把癌去掉或毁掉？如果不能，为什么？」「我的肝病是什么引起的？有没有在治？」「有没有这样的团队讨论过我的情况？」
39. 「肝癌是比较难治的一种癌」「这些话读起来不好受」等语气上的话是我们的。
40. 肺癌页里「开始治疗前应该有一份治疗计划」那句没有照搬，因为肝癌的原文里没有对应的话。

## 已摘录：新加坡全国按分期的 5 年生存率

来源：新加坡癌症登记 50 周年专刊附录 E1（男性）、E2（女性），「Liver & intrahepatic bile ducts」，所有年龄，2013–2017 年，相对生存率（括号里是 95% 可信区间）。

| 分期 | 男性 | 女性 | PDF 页码（男／女） |
|---|---|---|---|
| I 期 | 66.1%（60.9–71.1） | 65.6%（56.6–73.5） | 194／234 |
| II 期 | 45.1%（39.6–50.5） | 47.4%（37.2–57.2） | 195／235 |
| III 期 | 11.6%（9.1–14.4） | 6.5%（3.6–10.5） | 196／236 |
| IV 期 | 2.8%（1.9–4.1） | 没有计算（表里是星号）；3 年 2.4%（1.1–4.5），1 年 15.8%（12.2–19.8） | 197／237 |

### 统计口径

- Period 方法：说的是 2013–2017 年这几年间的生存情况，也算进了更早确诊的人。所以页面写「2013 到 2017 年数据」，不写「2013 到 2017 年确诊」。
- 分期：2003–2009 年确诊的用 AJCC 第 6 版，2010–2017 年用第 7 版。
- 15 岁及以上。附录没有说做过年龄标准化。

### 怎么核对的

- 每一页先转成图、转正、放大读数，再在这一页的文字层里查可信区间，九个区间各恰好出现一次，前面紧挨着读到的数字。
- 页面标题（males／females，Stage I／II／III／IV）和「Liver & intrahepatic bile ducts」这一栏，用程序在同一页的文字里确认过。

## 其他已有的数据（没写进页面）

- 年报 2023 表 3.1.1，男性 5 年生存率其他几期：1978–1982 年 0.5%，1988–1992 年 1.4%，1998–2002 年 9.5%，2008–2012 年 21.8%，2018–2022 年 27.0%，2023 年单年 27.5%。
- 年报 2023 表 3.2.1，男性确诊时分期（I／II／III／IV）：2003–2007 年 11.4／12.4／32.5／43.7；2008–2012 年 22.7／19.4／30.4／27.4；2013–2017 年 26.8／17.8／28.6／26.8；2018–2022 年 36.2／14.7／24.5／24.6。
- 专刊 9.4 节：2013–2017 年男性 2,705 人；I、II 期比例从 2008 年的 31.3% 升到 2017 年的 45.0%。
- SEER：新发病率每年每 10 万人 9.5，死亡率 6.6；确诊年龄中位数 68 岁。
- HP：没有治疗的早期病人，旧的报告里 3 年生存率 13% 到 21%；符合条件做移植的，5 年生存率约 70%。

## 还没做

- 医生和药师审核（最要紧）。
- 副作用和在家怎么应对的页面；每种药单独一页；胆管癌页面。
- 新加坡以外的本地指南；更多国家和地区的数字。
- 结直肠癌页里那句对世卫清单的说明（见第 27 条），由负责那一页的人决定要不要改。
- README 和框架文档里登记这一页（由主会话做）。
