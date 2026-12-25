# 肿瘤资料库总框架

> 草案 · 2026-11-25
>
> 这份文件回答三件事：资料库要覆盖什么，资料从哪里找，按什么顺序做。怎么写、怎么审核、怎么上线，见[《肿瘤资料库起步方案》](knowledge-base-plan.md)。

## 1. 从哪个问题出发

家里有人确诊癌症，第一个问题几乎都是：**还能活多久？能治好吗？** 用什么药、怎么治，说到底都是为了回答这个问题。

所以资料库按普通人心里的问题来组织，不按医学教科书的章节。最要紧的问题放在最前面，先把它讲清楚、讲诚实，其他内容都围绕它展开。

排顺序是这样，写每一句话也是这样：站在病人和家属的心理去想，他们此刻最担心什么、最想先知道什么、读到这句话会是什么感受。

医学知识本身各国通用；但「能活多久」的数字、能用上什么药、看病花多少钱，各国都不一样。所以通用的知识只写一份，各国不一样的部分单独补，翻译也单独做。

## 2. 框架由三部分组成

| 部分 | 管什么 | 例子 |
|---|---|---|
| **内容** | 全球通用的医学知识 | 「5 年生存率」是什么意思；化疗后发热怎么办 |
| **地区** | 各国、各地区不一样的信息 | 当地按分期的生存率；药在当地叫什么、能不能报销；急救电话 |
| **语言** | 同一份内容的不同语言版本 | 英文（主版本）、简体中文…… |

「能活多久」的数字尤其要分地区。同一种癌，在不同国家的生存率可能差很多：2010 到 2014 年确诊的乳腺癌，5 年生存率在美国约为 90%，在印度约为 66%（CONCORD-3 全球研究）。

内容分三级，从上往下：**问题**（6 个）→ **主题**（约 50 个）→ **条目**（具体的癌种、药物、症状、检查指标）。

## 3. 六个问题

### 3.1 总览

| 顺序 | 问题 | 讲什么 |
|---|---|---|
| 1 | **还能活多久？能治好吗？** | 怎么看懂自己的病情和生存数据，哪些因素会让前景更好或更差，怎么跟医生谈 |
| 2 | **怎么治，能活得更久、更好？** | 治疗目标是什么，各种治疗能带来什么，还有没有别的机会 |
| 3 | **治疗难不难受？怎么扛过去？** | 副作用和症状，什么时候要马上去医院，治疗期间怎么过日子 |
| 4 | **要花多少钱？** | 钱花在哪，医保和援助，怎么和医生商量 |
| 5 | **家里人该怎么做？** | 要不要告诉病人，怎么陪伴，家属自己怎么撑住 |
| 6 | **以后会怎样？** | 复查和复发，晚期，最后的日子 |

网站首页就放这六个问题，第一个就是「还能活多久」。

### 3.2 每个问题下的主题

「主要来源」指改写所依据的原文；NCI（美国国家癌症研究所）讲得少的地方，另列「补充来源」。找不到来源的主题，在核对来源时标出来（见第 7 节）。

**问题 1：还能活多久？能治好吗？**

- 先弄清三件事：什么癌、第几期、什么分型。这三样决定了大部分答案；它们写在病理报告和基因检测报告的哪里
- 「5 年生存率」是什么意思：不是「只能活 5 年」，而是确诊 5 年后还活着的人占多少（和同龄的普通人相比）
- 「中位生存期」是什么意思：一半的人活得比这个时间长
- 统计数字说的是一大群人，不能预测某一个人
- 哪些因素会让前景更好或更差：分期、分型和基因、身体状况、年龄、能不能手术、对治疗的反应
- 治好、缓解、带瘤生存，分别是什么意思
- 已经挺过一段时间以后，再看前景会不一样
- 数字为什么总是偏旧：统计的是几年前确诊的人，新疗法让数字一直在变好
- 怎么跟医生谈「还能活多久」：可以问哪些问题；想知道多少，由自己决定
- 如果决定不治疗，会怎样
- 条目：每个癌种一页，开头就是按分期的生存数据（见 3.3）
- 主要来源：[Understanding Cancer Prognosis](https://www.cancer.gov/about-cancer/diagnosis-staging/prognosis)；NCI 各癌种患者版资料里「影响预后的因素」一节；[Staging](https://www.cancer.gov/about-cancer/diagnosis-staging/staging)、[Pathology Reports](https://www.cancer.gov/about-cancer/diagnosis-staging/diagnosis/pathology-reports-fact-sheet)、[Biomarker Testing](https://www.cancer.gov/about-cancer/treatment/types/biomarker-testing-cancer-treatment)
- 生存数据：美国用 NCI 的 [SEER 癌症统计](https://seer.cancer.gov/statfacts/)，每个癌种都按分期给出 5 年生存率；新加坡用国家疾病登记处的数据（年报有各癌种的数字；按分期的数字在登记处的 50 周年专刊里）；其他地区用当地数据，没有的参考 CONCORD 全球研究

**问题 2：怎么治，能活得更久、更好？**

- 先问清治疗目标：是想治好，是长期控制，还是减轻症状
- 治疗方案是怎么定的：指南、多学科会诊
- 各种治疗分别能带来什么、代价是什么（每种一个主题）：手术、放疗、化疗、靶向治疗、免疫治疗、内分泌（激素）治疗、介入和消融、干细胞移植
- 基因检测：为什么可能改变治疗方案和前景
- 临床试验：多一个机会，有哪些风险和保护
- 要不要再找一家医院看看
- 偏方和保健品：哪些会耽误治疗，哪些会影响抗癌药
- 条目：每种药一条，开头先讲「在研究里带来了什么」：治好的机会或生存时间有没有提高、提高多少，再讲副作用
- 主要来源：[Types of Treatment](https://www.cancer.gov/about-cancer/treatment/types)、[Complementary & Alternative Medicine](https://www.cancer.gov/about-cancer/treatment/cam)
- 补充来源：药物看药品说明书（美国 FDA 批准的说明书可以在 [DailyMed](https://dailymed.nlm.nih.gov/dailymed/) 查到）和欧洲药品管理局（EMA）给公众写的[药品概述](https://www.ema.europa.eu/en/medicines)；补充疗法看美国国家补充与整合健康中心（NCCIH）的[癌症与补充疗法](https://www.nccih.nih.gov/health/cancer-and-complementary-health-approaches-what-you-need-to-know)

**问题 3：治疗难不难受？怎么扛过去？**

- 最先看：出现哪些情况要马上去急诊（地区补充里写上当地急救电话）
- 常见副作用和症状（每种一条）：发热和感染、恶心呕吐、腹泻和便秘、口腔和咽喉问题、疲乏、贫血和出血、食欲下降和体重下降、脱发、皮肤和指甲变化、手脚麻木、疼痛、睡眠问题、水肿、记忆力下降、生育和性功能、免疫治疗引起的器官炎症、放疗引起的局部反应
- 吃什么：营养原则，忌口的误区
- 预防感染：日常卫生、饮食卫生、打疫苗
- 输液港和 PICC 的日常护理
- 运动和休息
- 在家用药和记录：服药表、症状记录、复诊带什么
- 检查指标：血常规、肝肾功能为什么要常查，怎么看（每项一条）
- 主要来源：[Side Effects](https://www.cancer.gov/about-cancer/treatment/side-effects)（每个症状都有单独一页）、[Day-to-Day Life](https://www.cancer.gov/about-cancer/coping/day-to-day)、[Nutrition Problems](https://www.cancer.gov/about-cancer/treatment/side-effects/nutrition)
- 补充来源：美国疾控中心（CDC）给正在化疗的患者写的[预防感染资料](https://www.cdc.gov/cancer-preventing-infections/patients/)；美国国家医学图书馆 MedlinePlus 的[检查项目](https://medlineplus.gov/lab-tests/)

**问题 4：要花多少钱？**

- 钱主要花在哪：检查、手术、药、住院、护理
- 医保能报多少，商业保险怎么用
- 贵的药有没有援助：慈善赠药、患者援助项目
- 怎么和医生商量：有没有效果相近、负担轻一些的方案
- 这一部分几乎都写在地区补充里（第 4 节）
- 主要来源：各地官方机构，比如新加坡卫生部的癌症药物清单和健保双全（MediShield Life）；美国可参考 NCI 的 [Managing Cancer Costs](https://www.cancer.gov/about-cancer/managing-care/track-care-costs)

**问题 5：家里人该怎么做？**

- 要不要告诉病人实情、怎么说（各地文化差别很大）
- 病人的情绪：焦虑、抑郁到什么程度要找专业帮助
- 家属自己：照顾病人，也要照顾自己
- 怎么跟孩子说
- 陪着看病：整理病历和检查结果，陪诊时问什么，网上的说法怎么辨真假
- 身体形象和亲密关系
- 互助小组
- 主要来源：[Emotions and Cancer](https://www.cancer.gov/about-cancer/coping/feelings)、[Adjusting to Cancer](https://www.cancer.gov/about-cancer/coping/adjusting-to-cancer)、[Support for Caregivers](https://www.cancer.gov/about-cancer/coping/caregiver-support)、[Self-Image & Sexuality](https://www.cancer.gov/about-cancer/coping/self-image)、[Questions to Ask About Cancer](https://www.cancer.gov/about-cancer/coping/questions)、[Using Trusted Resources](https://www.cancer.gov/about-cancer/managing-care/using-trusted-resources)

**问题 6：以后会怎样？**

- 治疗结束后：复查查什么、多久查一次（具体安排写在各癌种页）
- 复查结果有波动怎么看
- 复发和转移
- 治疗的长期影响和康复；回到工作和生活；担心复发怎么办
- 晚期还能做什么：治疗目标从治好转向控制病情、保住生活质量
- 姑息治疗：不等于放弃，可以和抗癌治疗同时做
- 安宁疗护：什么时候考虑
- 提前写下自己的医疗意愿
- 最后的日子：会发生什么，怎么陪伴
- 告别和哀伤
- 主要来源：[Survivorship](https://www.cancer.gov/about-cancer/coping/survivorship)、[Follow-Up Medical Care](https://www.cancer.gov/about-cancer/coping/survivorship/follow-up-care)、[Late Effects](https://www.cancer.gov/about-cancer/coping/survivorship/late-effects)、[Recurrent Cancer](https://www.cancer.gov/types/recurrent-cancer)、[Metastatic Cancer](https://www.cancer.gov/types/metastatic-cancer)、[Advanced Cancer](https://www.cancer.gov/about-cancer/advanced-cancer)、[Choices for Care](https://www.cancer.gov/about-cancer/advanced-cancer/care-choices)、[Advance Directives](https://www.cancer.gov/about-cancer/managing-care/advance-directives)、[Last Days of Life](https://www.cancer.gov/about-cancer/advanced-cancer/caregivers/planning/last-days-pdq)、[Grief and Bereavement](https://www.cancer.gov/about-cancer/advanced-cancer/caregivers/planning/bereavement-pdq)

### 3.3 条目：癌种、药物、症状、检查指标

**癌种页。** 先写全球新发病例或死亡人数排前五的 6 种：肺癌、乳腺癌、结直肠癌、前列腺癌、胃癌、肝癌（IARC 2024 年全球估计）；再按各地区的需要补，比如新加坡最常见的十种癌里，还有淋巴系统肿瘤（如淋巴瘤）、女性的子宫癌和卵巢癌（新加坡癌症登记 2019 到 2023 年数据）；以及宫颈癌、胰腺癌、白血病等。每页的顺序：

1. 能活多久：按分期的生存数据，各地区分开写
2. 哪些因素会让前景更好或更差
3. 怎么诊断、怎么分期
4. 各期一般怎么治，能带来什么
5. 常用的药（链接到药物条目）
6. 治疗后怎么复查
7. 各地的诊疗指南（链接）

主要来源：[Cancer Types](https://www.cancer.gov/types) 下各癌种的患者版资料；生存数据的来源见问题 1。

**药物。** 从世界卫生组织《基本药物标准清单》（2025 年第 24 版）里的抗肿瘤药和辅助用药开始。这份清单只收被证明能把生存期延长至少 4 到 6 个月的抗癌药，正好对上「能不能活得更久」这个问题。再补癌种页里用到、但不在清单里的药。每条先讲能带来什么，再讲副作用和注意事项（写法见起步方案 4.1）。

**症状和检查指标。** 问题 3 里的每种副作用和症状、每项常用检查，各一条。

## 4. 地区

每个国家或地区一套补充资料，栏目相同：

| 栏目 | 写什么 |
|---|---|
| 生存数据 | 当地按癌种、分期的生存率；写清数据来源和统计年份 |
| 急救 | 当地急救电话；哪些情况直接去急诊 |
| 药品 | 当地的名称和商品名；有没有上市；能不能报销 |
| 诊疗指南 | 当地官方或权威学会的指南（链接） |
| 看病 | 去哪里看，挂什么科，怎么转诊 |
| 费用 | 医保、商业保险、药企或慈善机构的援助项目 |
| 临床试验 | 当地的试验登记平台 |
| 安宁疗护 | 当地的机构；在当地怎么提前写下医疗意愿 |

地区资料也从上往下找：先找当地的国家级官方机构（卫生部门、药品监管部门、医保部门、国家癌症中心），再找权威学会和大医院。

以新加坡为例：

- 国家疾病登记处（NRDO）：[新加坡癌症登记年报](https://www.nrdo.gov.sg/publications/singapore-cancer-registry-annual-report-2023/)，有发病、死亡和生存数据；按分期的生存数据在[登记 50 周年专刊](https://www.nrdo.gov.sg/publications/singapore-cancer-registry-50th-anniversary-monograph-1968-2017/)里；
- 医院公布的治疗结果：比如[国立大学癌症中心（NCIS）](https://www.ncis.com.sg/about-ncis/clinical-and-treatment-outcomes)公布了本院按分期的生存率，只代表这家医院的病人；
- 卫生部（MOH）：[癌症药物清单](https://www.moh.gov.sg/managing-expenses/schemes-and-subsidies/medishield-life/cancer-drug-list/)，只有清单上的癌症药物治疗，才能用健保双全（MediShield Life）和保健储蓄（MediSave）支付；
- 卫生科学局（HSA）：药品注册；
- 急救电话：995；
- 医院和癌症协会的患者资料（比如国立癌症中心 NCCS、新加坡癌症协会）：一般不允许转载，只放链接。

第一个地区先做新加坡，团队在新加坡。美国的信息在 NCI 和 SEER 里大多现成，可以第二个做。其他地区按同样的栏目，由当地的贡献者补。

## 5. 语言

- **一份主版本，多份译本。** 主版本用英文（2026-11-25 定下），理由有三：
  - 权威来源大多是英文，先在同一种语言里讲明白，最不容易走样；
  - 全球的贡献者和审核者都能参与；
  - 其他语言都从同一份主版本翻译，各语言的内容才能保持一致。
- 每份译本记下译自主版本的哪一版。主版本一改，译本自动标为「待更新」。
- 译本不只是逐字翻译：可以补上这种语言的读者常问的问题和常见说法（比如中文读者常问的「发物」），但医学结论必须和主版本一致。
- 每种语言都要由懂这种语言的医生或药师审核后才能发布。
- 第一批语言：英文（主版本）和简体中文。新加坡通用英文，也用简体中文，两种都用得上。

## 6. 怎么讲「还能活多久」

这是资料库最要紧、也最难写的部分，单独定几条规矩：

1. **先给方向，再给数字。** 先用一句话说大多数人的情况，比如「发现得早，大多数人能治好」；具体数字放在下面，读者自己决定要不要往下看。
2. **想知道多少，由自己决定。** 有人想知道具体数字，有人不想，两种都正常。病人和家属也可以分开看。
3. **每个数字都说清楚**：哪个国家的数据、哪些年确诊的人、指的是什么。比如「5 年生存率」不是只能活 5 年。
4. **数字旁边写上会让它变好的因素**：分型和基因、身体状况、对治疗的反应、新的疗法。
5. **不替任何人算命。** 不做个人的生存预测；具体到一个人，请主治医生结合病情判断。
6. **不美化，也不吓人。** 晚期的数字照实写，同时写清还能做什么、怎么让日子过得好一些。
7. **分期的说法要对上。** 美国 SEER 把分期分成「局限、区域、远处」三档，和报告上的 I 到 IV 期不完全对应；页面上要讲清怎么大致对应。

## 7. 资料怎么从上往下找

**先看问题需要什么资料。** 比如回答「还能活多久」需要两样：讲清楚概念的（NCI 的 Understanding Cancer Prognosis），和给出数字的（美国 SEER、新加坡癌症登记、CONCORD 全球研究）。

**为什么不只靠 NCI：** NCI 当主干最合适，通用知识最全，文字也允许改写。但只靠它不够：

- **药物讲得太少**：NCI 的单药页面只讲这个药被批准用于哪些癌症（比如[卡培他滨](https://www.cancer.gov/about-cancer/treatment/drugs/capecitabine)），没讲能带来多少好处、副作用、在家怎么应对；
- **检查指标不全**：有肿瘤标志物和病理报告的说明，但血常规这类常规化验没有逐项讲；
- **只讲美国**：生存数字、药名、上市情况、看病流程都是美国的；
- **没法交叉核对**：只有一家来源，它错了，我们也跟着错；
- **对方一变，我们就断**：改版、删页、停止更新，都会直接影响我们。

所以每个节点按这个顺序找资料：

1. **先定优先级**：哪些癌种先写，看 IARC（世界卫生组织下属的国际癌症研究机构）的全球统计；哪些药先写，看世界卫生组织的《基本药物标准清单》。这两份只用来排先后，不改写它们的文字。
2. **再写正文**：主干用 NCI 对应的页面。NCI 讲得少的地方用补充来源：生存数字看 SEER 和各地的癌症中心，药物看药品说明书和 EMA 的药品概述，检查指标看 MedlinePlus，发热和感染看 CDC，补充疗法看 NCCIH。使用规定见起步方案第 2 节。
3. **交叉核对**：关键说法（生存数字、危险信号、什么时候必须去医院、剂量和禁忌）至少要有两家权威来源对得上。第二家可以是只能放链接的来源，比如梅奥诊所、各国癌症协会。对不上的，交给审核的医生或药师决定。
4. **补地区信息**：找当地的官方机构（第 4 节）。
5. **加延伸阅读**：不允许改写的权威来源，只放链接。
6. **找不到来源就先空着**：标为「缺来源」，不自己编。

每个来源都记下访问日期，并存一份原文快照。对方改版或删页以后，也能查到当时依据的是什么。

## 8. 按什么顺序做

1. **定框架**：把六个问题和下面的主题列全，每个节点标好主要来源。再找一批家属真实问过的问题来检验：每个问题都应该能放进某个节点；放不进去，就说明框架漏了东西。
2. **先做核心**：写「还能活多久」的总览，再写 6 个常见癌种页的第一部分，也就是按分期的生存数据，先做美国和新加坡两套（新加坡按分期的数字来自登记处的 50 周年专刊）。
3. **写另外 5 个问题的总览。**
4. **写主题**：先写最急需的，比如「5 年生存率是什么意思」、治疗目标、各种治疗能带来什么、出现哪些情况要马上去急诊、发热和感染。
5. **写条目**：把 6 个癌种页补全；药物从基本药物清单开始，按癌种页里用到的先后写；症状和检查指标从最常见的开始。
6. **地区补充和译本跟着做**：每写完一条英文主版本，就补上新加坡的信息，出简体中文版。

## 9. 规模和边界

**大概的规模**：6 篇问题总览，约 50 个主题；条目有二三十个癌种、几百种药、几十种症状和检查指标。全部写完要很长时间，所以按第 8 节的顺序，从最要紧的开始。

**暂不覆盖**：

- 儿童和青少年癌症：需要单独的内容和儿科审核者，以后再加；
- 面向健康人群的预防和筛查：只讲家里人的遗传风险和要不要检查；
- 罕见癌种：先写常见的；
- 科研进展和新闻；
- 个人病历管理：已决定不做，专心做资料库（见起步方案第 9 节）。

## 10. 参考

- [NCI：Understanding Cancer Prognosis](https://www.cancer.gov/about-cancer/diagnosis-staging/prognosis)
- [SEER：Cancer Stat Facts](https://seer.cancer.gov/statfacts/)。以[肺癌](https://seer.cancer.gov/statfacts/html/lungb.html)为例：5 年相对生存率 29.5%；按分期，局限期 65.5%、区域 38.2%、远处转移 10.5%（2016 到 2022 年的数据）
- [CONCORD-3（《柳叶刀》2018）](https://pubmed.ncbi.nlm.nih.gov/29395269/)；[CONCORD-4 介绍](https://www.lshtm.ac.uk/newsevents/events/global-surveillance-trends-population-based-cancer-survival-1990-2022-concord-4)
- [IARC：全球癌症统计 2024（2026 年 7 月发布）](https://www.iarc.who.int/news-events/global-cancer-statistics-2024-globocan-estimates-of-incidence-and-mortality-worldwide-for-34-cancers-in-186-countries/)
- [世界卫生组织：2025 年基本药物标准清单更新](https://www.who.int/news/item/05-09-2025-who-updates-list-of-essential-medicines-to-include-key-cancer--diabetes-treatments)
- [新加坡癌症登记年报 2023](https://www.nrdo.gov.sg/publications/singapore-cancer-registry-annual-report-2023/)（国家疾病登记处，2025 年 12 月发布）；[新加坡癌症登记 50 周年专刊（1968–2017）](https://www.nrdo.gov.sg/publications/singapore-cancer-registry-50th-anniversary-monograph-1968-2017/)
- [NCIS：Clinical and Treatment Outcomes](https://www.ncis.com.sg/about-ncis/clinical-and-treatment-outcomes)（单家医院按分期的生存率）
- [NCI：About Cancer](https://www.cancer.gov/about-cancer)、[Cancer Types](https://www.cancer.gov/types)
