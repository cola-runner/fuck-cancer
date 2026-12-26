# 核对记录：乳腺癌

> 对象：`en.md`（英文主版本，2026-12-25 草稿，写了开头、「还能活多久」「怎么治」；2026-12-25 当天又补了「治疗前要做哪些检查」「常用的药」「治完以后怎么复查」三部分）、`zh-Hans.md`、`regions/SG.md`、`regions/SG.zh-Hans.md`、`regions/US.md`、`regions/US.zh-Hans.md`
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
| 你可能会听到的药名 | 原来这里有一份折叠的药名清单（化疗 12 种，内分泌治疗 7 种，靶向治疗 14 种，免疫治疗 1 种）。补写「常用的药」以后，这份清单已经并进新的一节，这里只留一句指向它的话 | NCI 四个治疗页面的药名清单，逐个在原文里查到 |
| 各期一般怎么治 | 0 期；I 到 III 期（早期和局部晚期分开）；IV 期；复发 | NCI，Breast Cancer Treatment by Stage；Ductal Carcinoma in Situ (DCIS)；Metastatic Breast Cancer；Stages of Breast Cancer（"Recurrent breast cancer"） |
| 临床试验 | 治疗类的临床试验测试新的治疗，或现有治疗的新用法 | NCI，Metastatic Breast Cancer |
| 副作用 | 内分泌治疗的副作用可以通过换药或调整剂量减轻，先和医生商量；某些抗抑郁药会让他莫昔芬效果变差，用药前把所有在用的药告诉医生 | NCI，Hormone Therapy for Breast Cancer |
| 现在能做的一件事 | 5 个问题 | NCI，Questions to Ask Your Doctor about Treatment，原话照搬 |

## 主版本新增「治疗前要做哪些检查」：对得上的

| 段落 | 我们写的（摘要） | 原文依据 |
|---|---|---|
| 开头 | 弄清扩散到哪一步叫分期；知道分期才能定方案 | NCI，How Breast Cancer Is Diagnosed："The process of learning how far the cancer has spread is called staging"；"It is important to know the stage of breast cancer to plan treatment" |
| 问病史和体格检查 | 问本人和家族病史；体格检查，包括检查乳房 | 同上："ask about your personal and family medical history"；"do a physical exam, including a clinical breast exam" |
| 影像检查 | 诊断性乳腺 X 线摄影、乳腺超声、乳腺磁共振各是什么 | 同上，"Imaging tests to diagnose breast cancer" |
| 影像检查 | 确诊时两侧乳房都拍，排除另一侧也有癌；磁共振是有医学上的理由时才做 | NCI，乳腺癌治疗（PDQ®）医生版，"Diagnosis"："bilateral mammography at the time of diagnosis to rule out synchronous disease"；"Breast magnetic resonance imaging (MRI), if clinically indicated" |
| 活检 | 只有活检才能确诊；细针、粗针、影像引导、手术活检；通常当天回家 | NCI，How Breast Cancer Is Diagnosed，"Biopsy for breast cancer" |
| 病理报告 | 写明癌从哪里开始、是不是浸润性、分级 | 同上："where in the breast the cancer started, such as the ducts or lobes"；"the tumor grade"；"whether the cancer has spread to nearby normal tissue" |
| 激素受体和 HER2 | 所有乳腺癌都要测 ER、PR、HER2；定分期和定方案都要用；多数用确诊时的标本；Ki-67 | NCI，How Breast Cancer Is Diagnosed："All breast cancers are tested for…"；NCI，Tests for Breast Cancer Biomarkers |
| 激素受体和 HER2 | HER2 最常用 IHC 和 FISH 两种方法 | MedlinePlus，HER2 Tumor Marker Test："The most common are: IHC… FISH…" |
| 多基因检测 | 看基因的活跃程度；帮助判断扩散或复发的可能；用于淋巴结 0 到 3 个的早期乳腺癌；三个例子；多用已取下的组织 | NCI，How Breast Cancer Is Diagnosed，"Multigene tests to predict risk of recurrence" |
| 查淋巴结 | 前哨淋巴结活检是什么；通常和切肿瘤的手术一起做，也可以之前或之后 | 同上，"Sentinel lymph node biopsy" 和配图说明 |
| 看有没有扩散 | CT、骨扫描、PET 各是什么 | 同上，"Imaging tests to stage breast cancer" |
| 遗传咨询和基因检测 | 用血、唾液或口腔拭子；查 BRCA1、BRCA2 或其他基因；有助于选治疗；7 种可能建议检测的情况；遗传咨询师能做什么 | 同上，"Genetic counseling and testing" |
| 遗传咨询和基因检测 | 奥拉帕利、他拉唑帕利用于 BRCA1 或 BRCA2 有变化的乳腺癌 | NCI，Targeted Therapy for Breast Cancer，"Targeted therapy for BRCA-positive breast cancer" |
| 一定要问 | 内分泌治疗只对有激素受体的癌有效；HER2 结果帮助判断抗 HER2 的药有没有用；结果会变，复发后可能要再活检 | NCI，Hormone Therapy for Breast Cancer："Tumors that lack hormone receptors (HR negative) do not respond to hormone therapy"；NCI，Tests for Breast Cancer Biomarkers："HER2 status helps determine whether drugs that target HER2 will help treat the cancer"；"Hormone receptor status can change over time…"；MedlinePlus 的 ER/PR 和 HER2 两页说法一致 |
| 等结果 | 问什么时候出结果、怎么通知；到时间没消息可以主动问 | NCI，How Breast Cancer Is Diagnosed，"Waiting for test results" |
| 第二意见 | 确认诊断和方案；要带上检查结果和报告；第二位医生看病理报告、切片、片子；很常见，大多数医生欢迎 | 同上，"Getting a second opinion"；NCI，Finding Cancer Care："Getting a second opinion is very common"；"Most doctors welcome a second opinion" |

## 主版本新增「常用的药」：对得上的

| 段落 | 我们写的（摘要） | 原文依据 |
|---|---|---|
| 主要的药（表） | 五类药各自给谁用、起什么作用 | NCI 四个治疗页面各自的定义句；免疫治疗只用于三阴性：NCI，Immunotherapy for Breast Cancer |
| 主要的药（表） | 每类里列的药名（内分泌治疗 7 个，抗 HER2 4 个，化疗 9 个，其他靶向 6 个，免疫治疗 1 个） | NCI，Hormone Therapy / Targeted Therapy / Chemotherapy / Immunotherapy for Breast Cancer 的药名清单；ado-trastuzumab emtansine、trastuzumab deruxtecan、sacituzumab govitecan 的全名见第 32 条 |
| 主要的药（表） | 哌柏西利、瑞波西利、阿贝西利叫 CDK4/6 抑制剂；奥拉帕利、他拉唑帕利属于 PARP 抑制剂 | NCI，乳腺癌治疗（PDQ®）医生版："Three oral CDK4/6 inhibitors are currently available: palbociclib, ribociclib, and abemaciclib"；"oral PARP inhibitors have shown activity"，下面分别是 olaparib 和 talazoparib 的证据 |
| 主要的药（表） | 亮丙瑞林也叫 leuprorelin | NCI 药物词典，leuprolide acetate 的别名里有 "leuprorelin acetate" |
| 表下面一段 | 化疗和抗 HER2 药、帕博利珠单抗、内分泌治疗搭配 | NCI，Chemotherapy for Breast Cancer，"Chemotherapy may also be combined with other kinds of drugs" |
| 内分泌治疗用的药（表） | 四种药各自的作用、药名、给谁用 | NCI，Hormone Therapy for Breast Cancer，"What types of hormone therapy are used for breast cancer?" 和 "Treatment of advanced, metastatic, or recurrent breast cancer" |
| 内分泌治疗 · 几点 | 术后用来降低复发和新发的风险；先他莫昔芬 2 到 3 年、再芳香化酶抑制剂 2 到 3 年；卵巢可以用手术或放疗永久去势；男性的用法 | 同上："Adjuvant therapy for early-stage breast cancer"；"One common switching strategy…"；"Ovarian ablation can be done surgically… or by treatment with radiation. This type of ovarian ablation is permanent"；两句关于男性的话 |
| 方案的名字 | 联合用药通常比单药好；AC、AC-T、TAC、CAF、CMF、FEC（也叫 CEF） | NCI，Drugs Approved for Breast Cancer 列出的 6 个方案，以及每个方案各自的页面 |
| 方案的名字 | EC；TCH；AC-T 里第三种药有时是多西他赛 | NCI，乳腺癌治疗（PDQ®）医生版："EC: Epirubicin and cyclophosphamide"；"docetaxel, carboplatin, plus trastuzumab (TCH…)"；"AC followed by docetaxel (AC-T)" |
| 方案的名字 | A 指 Adriamycin；T 可能指 Taxol 或 Taxotere | NCI 的 AC、AC-T、TAC 页面："doxorubicin hydrochloride (Adriamycin)"、"paclitaxel (Taxol)"、"docetaxel (Taxotere)" |
| 世卫清单（表） | 13 种药、剂型、为乳腺癌列入的用途、替代药 | 世界卫生组织基本药物标准清单第 24 版（2025 年），8.2.1、8.2.2、8.2.4 节，见下面「世卫清单逐药核对」 |
| 世卫清单 | 治癌的药在需要专科医疗条件的那一部分；曲妥珠单抗包括生物类似药；唑来膦酸是辅助用药 | 同上：补充清单的定义；"*including quality-assured biosimilars"；8.2.5 节 "zoledronic acid… Malignancy-related bone disease" |
| 世卫清单 · 不在清单上的 | 16 个药不在清单上或不是为乳腺癌列入 | 在清单全文里逐个搜药名，见下面「世卫清单逐药核对」 |
| 折叠清单 | 其他化疗药、其他抗 HER2 药、其他靶向药 | NCI，Chemotherapy / Targeted Therapy for Breast Cancer；长春瑞滨出自 PDQ 医生版 "Single agents that have shown activity in metastatic breast cancer" |
| 折叠清单 | 保护骨头的药：唑来膦酸、帕米膦酸、地舒单抗，用来减少骨骼问题 | NCI，乳腺癌治疗（PDQ®）医生版，"Bone-Modifying Therapy for Metastatic Breast Cancer"；zoledronate 是 zoledronic acid 的别名（NCI 药物词典） |
| 折叠清单 | 德曲妥珠单抗也可能用于 HER2 低表达 | NCI，Targeted Therapy for Breast Cancer，见第 49 条 |
| 折叠清单 | 美国的 18 个商品名 | NCI，Drugs Approved for Breast Cancer，逐个查到 |

### 世卫清单逐药核对

清单 PDF：<https://iris.who.int/server/api/core/bitstreams/17642505-ecd3-4940-a691-4f1dfa0d835a/content>（2026-12-25 下载）。用按版面和按阅读顺序两种方式提取文字，两边对照着读。

**为乳腺癌列入的（13 种，共 20 条适应证）：**

| 药 | 清单上的章节 | 清单写的适应证（只列乳腺癌） | 剂型 | 替代药 |
|---|---|---|---|---|
| capecitabine | 8.2.1 | Metastatic breast cancer | Tablet | 无 |
| carboplatin | 8.2.1 | Early stage breast cancer | Injection | 无 |
| cyclophosphamide | 8.2.1 | Early stage breast cancer；Metastatic breast cancer | Powder for injection；Solid oral dosage form | 无 |
| docetaxel | 8.2.1 | Early stage breast cancer；Metastatic breast cancer | Injection | 无 |
| doxorubicin | 8.2.1 | Early stage breast cancer；Metastatic breast cancer | Injection；Powder for injection | 无 |
| fluorouracil | 8.2.1 | Early stage breast cancer | Injection | 无 |
| methotrexate | 8.2.1 | Early stage breast cancer | Concentrated injection；Injection；Powder for injection；Tablet | 无 |
| paclitaxel | 8.2.1 | Early stage breast cancer；Metastatic breast cancer | Injection | 无 |
| vinorelbine | 8.2.1 | Metastatic breast cancer | Capsule；Injection | 无 |
| trastuzumab | 8.2.2 | Early stage HER2-positive breast cancer；Metastatic HER2-positive breast cancer | Powder for injection | 无（注明含质量有保证的生物类似药） |
| anastrozole | 8.2.4 | Early stage breast cancer；Metastatic breast cancer | Tablet | "4th level ATC chemical subgroup (L02BG Aromatase inhibitors)" |
| leuprorelin | 8.2.4 | Early stage breast cancer（另有 Metastatic prostate cancer） | Injection（预充式注射器） | goserelin、triptorelin |
| tamoxifen | 8.2.4 | Early stage breast cancer；Metastatic breast cancer | Tablet | 无 |

**在清单上，但不是为乳腺癌列入的（6 种）：** pembrolizumab（宫颈癌、结直肠癌、非小细胞肺癌、黑色素瘤）；cisplatin；gemcitabine（上皮性卵巢癌、非小细胞肺癌）；everolimus（室管膜下巨细胞星形细胞瘤）；doxorubicin (as pegylated liposomal)（卡波西肉瘤）；letrozole（22.2 节，促排卵药；页面上只说它「没有以药名为乳腺癌列入」）。

**清单全文里搜不到的（31 个药名）：** epirubicin、eribulin、ixabepilone、albumin-bound paclitaxel、pertuzumab、ado-trastuzumab emtansine、trastuzumab deruxtecan、lapatinib、neratinib、tucatinib、margetuximab、含 hyaluronidase 的剂型、fulvestrant、exemestane、toremifene、camizestrant、elacestrant、vepdegestrant、palbociclib、ribociclib、abemaciclib、olaparib、talazoparib、sacituzumab govitecan、datopotamab deruxtecan、alpelisib、capivasertib、inavolisib、gedatolisib、pamidronate、denosumab。

goserelin 和 triptorelin 只作为 leuprorelin 的替代药出现。

## 主版本新增「治完以后怎么复查」：对得上的

| 段落 | 我们写的（摘要） | 原文依据 |
|---|---|---|
| 开头 | 很多人需要定期复查；复查是为了查复发、发现新的乳腺癌、处理治疗留下的问题 | NCI，Living with Breast Cancer & Survivorship，"Follow-up care"；NCI，乳腺癌治疗（PDQ®）医生版："To detect either recurrence in the ipsilateral breast… or a second primary cancer in the contralateral breast"；NCI，Follow-Up Medical Care |
| 开头 | 可能在几个月、几年、甚至几十年后复发 | NCI，Metastatic Breast Cancer："may develop months, years, or even decades after a person has completed treatment" |
| 复查通常查什么 | 没有症状的 I 到 III 期病人，随访可以只做体格检查和每年一次乳腺 X 线摄影；骨扫描、肝脏超声、胸片、肝功能不改善生存和生活质量；更早发现复发也不延长生存；多久复查、用哪些检查仍有争议 | NCI，乳腺癌治疗（PDQ®）医生版，"Posttherapy Surveillance of Stages I, II, and III Breast Cancer"，整段四句话都对上 |
| 复查安排（表） | 头 3 年每 3 到 6 个月、第 4 到 5 年每 6 到 12 个月、以后每年；乳腺 X 线摄影每年一次，保乳手术后第一次的时间；10 类不建议常规做的检查 | ASCO 2013 年指南更新版的摘要（PubMed 23129741），"RECOMMENDATIONS" 一段，逐句对上 |
| 复查安排 | 2013 年版看过新研究后没有改动 2006 年版的建议 | 同一份摘要："concluded that no revisions to the existing ASCO recommendations were warranted" |
| 复查安排 | 美国癌症协会和 ASCO 的指南：定期问病史和体检；筛查新的乳腺癌；不为查复发做常规化验和影像；留意是否坚持内分泌治疗、影响生活质量的症状、健康生活方式；为女性写的；多数证据不强 | ACS/ASCO 乳腺癌生存者照护指南的摘要（PubMed 26644543 和 26641959，两处摘要相同） |
| 复查安排 | NCI 患者页列出的复查项目里有乳腺磁共振、神经系统检查、盆腔检查 | NCI，Living with Breast Cancer & Survivorship |
| 内分泌治疗要用满 | 用满 5 年或更久的好处；潮热、盗汗常见；副作用可以换药或调剂量；停不停由自己决定 | NCI，Hormone Therapy for Breast Cancer，"How effective is hormone therapy?" 和 "What if side effects of hormone therapy interfere with my life?" |
| 内分泌治疗要用满 | 有些人可能再多用 5 年 | NCI，How Breast Cancer Is Diagnosed，Breast Cancer Index 一条："you may receive 5 more years of hormone therapy" |
| 随访计划 | 治疗结束应拿到随访计划；它是什么；和病历放一起 | NCI，Follow-Up Medical Care，"Getting a Follow-Up Care Plan" |
| 随访计划 | 新症状不一定是复发，也可能是感染或受伤；治疗过乳腺癌的人出现不寻常的症状要马上联系医生 | NCI，Follow-Up Medical Care；NCI，Metastatic Breast Cancer："it is important to contact your health care provider right away" |
| 警示症状 | 7 条 | 前 2 条：NCI，Breast Cancer Signs and Symptoms；后 5 条：NCI，Metastatic Breast Cancer 的症状清单，和 Signs and Symptoms 里转移性乳腺癌的那句话；黄疸的解释：NCI 癌症术语词典 |
| 淋巴水肿 | 很多乳腺癌病人会遇到；是什么；治疗可以减轻肿胀 | NCI，Living with Breast Cancer & Survivorship；NCI 癌症术语词典，lymphedema |
| 自己能做的 | 戒烟、少喝酒、饮食均衡、锻炼；保持活动可能降低复发风险、活得更久；锻炼前先和医生谈 | NCI，Follow-Up Medical Care，"Tips for Healthy Living" |
| 现在能做的一件事 | 4 个问题 | 前 3 个出自 NCI，Follow-Up Medical Care，原话照搬；第 4 个（内分泌治疗用多久）是我们加的（页面上写明了） |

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

**新增三部分（2026-12-25 补写）另外核对的：**

- 用程序在下载的原文里逐句查了 **259 个关键说法、数字和药名**（同样把空格、换行、引号和连字符统一以后再比对），全部找到。其中「治疗前要做哪些检查」77 条，「常用的药」116 条，「治完以后怎么复查」66 条。按来源分：NCI 的乳腺癌患者页面 165 条，NCI 的 PDQ 医生版 22 条，NCI 获批药物清单和 6 个联合方案页面 28 条，NCI 的 Follow-Up Medical Care 和 Finding Cancer Care 18 条，NCI 的词典 4 条，MedlinePlus 5 条，两份指南的摘要 15 条，世卫清单的说明文字 4 条。
- 世卫清单另外逐药核对了 **70 项**：13 种药为乳腺癌列入的 20 条适应证、13 个剂型，6 种「在清单上但不是为乳腺癌列入」的药，31 个在清单全文里搜不到的药名。见上面「世卫清单逐药核对」。
- 新增部分合计 **329 条**。加上原来的 267 条，这一页一共核对了 **596 条**。
- 新增三部分的英文版和中文版用程序比对过：数字一致（只有「three」和「3」、「December 2015」和「2015 年 12 月」这两处写法不同）；列表条数、表格行数、小标题数一致；中文版括号里的英文通用名都能在英文版里找到。
- 两个文件的 YAML 能解析，`<details>` 成对，相对链接和页内链接都能对上。
- **复核（2026-12-26）：** 补写这三部分的会话中途断了，没有交回报告。之后重新跑了一遍它留下的核对程序，259 条全部找到。世卫清单的表另外对着 PDF 页面图片看过（清单印刷页码第 28 到 35 页）：13 种药为乳腺癌列入的适应证、替代药，都和上面「世卫清单逐药核对」的表一致。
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

**药名**（第 31 到 34 条说的是原来「怎么治」里的折叠药名清单，它已经并进「常用的药」；新的问题见第 47 到 62 条）

31. **药名只列了一部分。** NCI 还列了：脂质体多柔比星、伊沙匹隆（ixabepilone）、白蛋白结合型紫杉醇、托瑞米芬（toremifene）、camizestrant、elacestrant、vepdegestrant、margetuximab、alpelisib、capivasertib、gedatolisib、inavolisib、datopotamab deruxtecan，以及曲妥珠单抗的皮下注射剂型。
32. **三个药名是从链接里补全的。** NCI 靶向治疗页面的正文只显示「ado-trastuzumab」「trastuzumab」「sacituzumab」，全名（ado-trastuzumab emtansine、fam-trastuzumab deruxtecan、sacituzumab govitecan）来自它们链接到的药物页面网址；「trastuzumab deruxtecan」和「sacituzumab govitecan」在 NCI 的正文里别处也出现过。
33. **NCI 把帕博利珠单抗同时列在「靶向治疗」（三阴性）和「免疫治疗」两个页面里。** 我们只放在免疫治疗下面。
34. **依维莫司**放在「激素受体阳性、通常和内分泌治疗一起用」这一组里，是照 NCI 的分组。
35. **中文药名**（共 34 个）是我们按通用名写的，下载的原文里没有中文名，请药师逐个确认，特别是：艾立布林、恩美曲妥珠单抗、德曲妥珠单抗、图卡替尼、哌柏西利、瑞波西利、他拉唑帕利、戈沙妥珠单抗。
36. **中文术语**请确认：保乳手术（肿块切除术）、乳房切除术、前哨淋巴结活检、导管原位癌、内分泌治疗（激素治疗）、局部晚期、基因表达检测和多基因检测、姑息治疗（舒缓治疗）。

**治疗前要做哪些检查**（2026-12-25 补写）

37. **「医生要弄清三件事：是不是癌，是哪一种乳腺癌，扩散到了哪一步」**是我们的归纳。
38. **「不是每个人每项都要做」**是我们加的。NCI 的患者页面只说 CT、骨扫描、PET「可能会做」，没有说哪些人不需要做。早期、没有症状的人通常要不要做全身影像检查，没有找到可以引用的出处，所以没有写。请医生确认要不要补一句。
39. **乳腺磁共振「有医学上的理由时才做」**，是对 PDQ 医生版「if clinically indicated」的转述。**「确诊时两侧乳房都拍」**也出自 PDQ 医生版。
40. **多基因检测**只写了三项检测共同的适用范围（早期，淋巴结 0 到 3 个）。各自的细节没有写：Oncotype DX 看 21 个基因，用于 ER 阳性、HER2 阴性；MammaPrint 看 70 个基因；Breast Cancer Index 看 11 个基因，用于激素受体阳性，预测确诊后 5 到 10 年内复发的风险。「帮助决定要不要化疗、内分泌治疗要不要多用几年」是把三项检测的说明合起来写的。
41. **建议做基因检测的情况**：NCI 列了 8 条，我们写了 7 条，没有写「小叶癌，并且家族里有人得过弥漫型胃癌」。
42. **「一定要问」这一段**：「这个答案决定了能用哪些药」是我们的话；「如果这些检测没有做，问一问为什么」是我们加的建议，是写给检测条件不足的地方的读者的。请确认语气是否合适。
43. **IHC 和 FISH** 出自 MedlinePlus。中文版里的「免疫组化」「荧光原位杂交」「钼靶」「空芯针活检」是我们加的中文叫法，原文里没有。
44. **第二意见**把 NCI 乳腺癌诊断页面和 Finding Cancer Care 两处的话合在了一起。
45. **没有写的检查**：血液检查（NCI 的 Metastatic Breast Cancer 页面提到用抽血看肝脏等器官的功能）、胸片、Ki-67 结果怎么用。

**常用的药**（2026-12-25 补写）

46. **五类药的分法**照 NCI 的页面分；把「抗 HER2 的靶向治疗」和「其他靶向治疗」分开，是任务要求的分法，NCI 是放在同一个「靶向治疗」页面里的。
47. **「主要的药」表里每一类挑哪些药**，是我们选的（表头写的是「你多半会听到的药」）。NCI 没有说哪些最常用。请医生确认选得是否合适，特别是化疗一栏的 9 种。
48. **CDK4/6 抑制剂、PARP 抑制剂**这两个类别名出自 PDQ 医生版，患者页面里没有。PDQ 医生版那句话说的是晚期乳腺癌；「和内分泌治疗一起用于激素受体阳性、HER2 阴性」出自患者页面，没有分早期晚期。
49. **HER2 低表达**：NCI 靶向治疗页面的原话是「such as trastuzumab and trastuzumab deruxtecan, may also be used for HER-low breast cancer」。我们只写了德曲妥珠单抗，没有写曲妥珠单抗。理由是我们自己的判断：这句话读起来像是排版时把一个药名拆成了两个。请医生确认。
50. **戈沙妥珠单抗**在主表里只放在三阴性一栏；NCI 也把它列在激素受体阳性下面，折叠清单里写了。**帕博利珠单抗**：NCI 同时列在靶向治疗（三阴性）和免疫治疗两页，我们只算免疫治疗（同第 33 条）。
51. **内分泌治疗表**：「在乳腺细胞里挡住雌激素的药」「挡住并破坏雌激素受体的药」是我们给 SERM、SERD 起的通俗说法。GnRH 激动剂「给谁用：还没有绝经的女性」是从 NCI 的说明推出来的。SERD 一行只写了氟维司群的用途；camizestrant、elacestrant、vepdegestrant 给谁用，NCI 这一页没有写。
52. **没有「怎么用」一栏**：NCI 的 Hormone Therapy for Breast Cancer 没有写各种药是口服还是打针，所以没有写。
53. **方案的名字**：AC、AC-T、CAF、CMF、FEC、TAC 出自 NCI 的药物页面；EC、TCH 出自 PDQ 医生版。AC-T 里的 T，NCI 药物页面写的是紫杉醇，PDQ 医生版有一处写的是多西他赛，两种都照实写了。先用 AC、再用 T 的先后顺序，NCI 药物页面没有写，我们也没有写。常见的 TC、TCHP、剂量密集方案等没有写：TCHP 在 PDQ 医生版里搜不到，其他的没有找到明确的定义。
54. **世卫清单的表**：「早期乳腺癌」「已经扩散的乳腺癌」对应清单原文的「Early stage breast cancer」「Metastatic breast cancer」。剂型做了简化：「Powder for injection」「Concentrated injection」都写成注射剂；环磷酰胺的「Solid oral dosage form」写成「片剂或胶囊」。
55. **芳香化酶抑制剂的替代药**：世卫写的是一类药（ATC 分类 L02BG），没有逐个列名。我们说来曲唑和依西美坦属于这一类，依据是 NCI 把这三种都列为芳香化酶抑制剂。来曲唑在世卫清单 22.2 节（促排卵药）另有列入，页面上没有提。
56. **世卫清单上只为早期或只为晚期列入的药**，照实写了：亮丙瑞林、卡铂、氟尿嘧啶、甲氨蝶呤只有「早期」；卡培他滨、长春瑞滨只有「已经扩散」。实际用药不限于此，页面上没有展开。
57. **长春瑞滨**：NCI 的患者页面和获批药物清单里都没有，只出现在 PDQ 医生版「对转移性乳腺癌有效的单药」里。因为世卫清单为乳腺癌列入了它，所以放进了表里。
58. **「生物类似药」的解释**（按照和原研药高度相似的要求做出来的药）是我们写的，请药师确认。
59. **「不在世卫清单上的药，仍然可能会用到」**是我们的话。世卫清单收药的标准、清单外的药贵不贵、值不值得争取，页面上都没有写。请确认这样写会不会误导。
60. **保护骨头的药**出自 PDQ 医生版讲转移性乳腺癌的一节。NCI 获批药物清单里有帕米膦酸，没有唑来膦酸和地舒单抗。早期乳腺癌用不用这类药，PDQ 医生版说「作用不明确」，页面上没有写。
61. **NCI 获批药物清单里还有、页面上没有写的**：atezolizumab（Tecentriq）、megestrol acetate、thiotepa、vinblastine、imlunestrant（Inluriyo）、瑞波西利和来曲唑的合并包装，以及用于预防的 raloxifene。其中 atezolizumab 值得注意：NCI 的免疫治疗页面说帕博利珠单抗是唯一获批用于乳腺癌的免疫治疗药，两个页面不一致，我们照免疫治疗页面写。PDQ 医生版里还提到 mitoxantrone、vincristine、mitomycin、clodronate。
62. **新增的中文药名**请药师确认：托瑞米芬、曲普瑞林、长春瑞滨、脂质体多柔比星、白蛋白结合型紫杉醇、阿培利司、卡匹色替、唑来膦酸、帕米膦酸、地舒单抗、透明质酸酶。下面这些没有把握，只写了英文：camizestrant、elacestrant、vepdegestrant、margetuximab、inavolisib、gedatolisib、datopotamab deruxtecan。

**治完以后怎么复查**（2026-12-25 补写）

63. **「可以接受的随访只需要体格检查和每年一次乳腺 X 线摄影」**出自 PDQ 医生版（2025-04-25 更新），它依据的随机试验是 1994 年的，引用的指南是 ASCO 2006 年版。**「检查不是越多越好」「这并不说明漏掉了什么」**是我们的话。请医生确认：在今天这是否仍然成立；这样写会不会让该做检查的人不去做。
64. **ASCO 2013 年指南只读了摘要**（通过 PubMed），没有读全文。摘要里「1 year after the initial mammogram」的「initial mammogram」指哪一次，摘要没有解释，我们照字面写成「最初那次乳腺 X 线摄影」。做了乳房切除术的人怎么拍（另一侧乳房），摘要没有写，页面上也没有写。
65. **美国癌症协会和 ASCO 的指南也只读了摘要。** 年份：PubMed 显示 2015-12-07 在网上发表，正式刊出是 2016 年初（CA 2016 年 1–2 月号，JCO 2016 年 2 月号）。页面上写「2015 年 12 月发表」。「筛查新的乳腺癌」具体怎么做，摘要没有写。这份指南是否已有更新的版本，没有查。
66. **磁共振**：ASCO 指南不建议把它当作常规复查项目；NCI 的患者页面把乳腺磁共振列为复查时可能做的检查；PDQ 医生版说它的作用「仍在变化」。页面上两边都写了，并说「医生也可能有理由多加一项」，后半句是我们的话。
67. **「乳腺癌可能在治疗结束后几个月、几年、甚至几十年以后复发」**：NCI 的原话说的是转移性乳腺癌的发生。
68. **内分泌治疗用多久**：NCI 患者页面说「5 年或更久」；PDQ 医生版说最合适的疗程还不明确，多数证据支持至少 5 年，他莫昔芬用 10 年优于更短的疗程。页面上没有写具体年数，只写了「5 年或更久」和「有些人可能再多用 5 年」。小标题「要用满疗程」、「先和医生商量，再决定停不停」是我们的概括。能降低多少风险，没有写。
69. **警示症状**把 NCI 的两页合在了一起：乳房局部的变化（Signs and Symptoms）和转移的症状（Metastatic Breast Cancer）。把初次发病的局部症状用作治疗后要留意的症状，是我们的做法。乳房切除术后胸壁和疤痕处的变化、脊髓受压的症状（腿无力、大小便失禁）、高钙血症，没有找到写给病人的出处，没有写。
70. **淋巴水肿**：NCI 的乳腺癌页面只提到名字，解释用的是 NCI 术语词典（「通常在手臂或腿」）。乳腺癌治疗后主要是手臂，没有出处，所以没有改。其他远期影响没有写：芳香化酶抑制剂和骨质疏松、某些药和心脏、生育、更年期症状。
71. **他莫昔芬和子宫**：用他莫昔芬的人出现不正常的阴道出血要去看医生，这一条在这次读的来源里没有找到写给病人的说法，没有写。请医生确认要不要补。
72. **锻炼**：「保持活动可能有助于降低复发的风险、活得更久」是 NCI 的 Follow-Up Medical Care 对所有癌症说的，不是专指乳腺癌。
73. **男性**：两份指南都是按女性写的，页面上只在第二份指南那里提了一句。
74. **转移性乳腺癌（IV 期）的人怎么随访**，这一节没有写；这一节说的是 I 到 III 期治疗结束以后。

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
- **这一页其余部分**：治疗前的检查、常用的药、治完以后怎么复查，2026-12-25 已补写。各国的诊疗指南、副作用、每种药自己的一页，还没写。
- **新增三部分没能找到出处、所以没写的**：哪些人不需要做全身影像检查；各种内分泌治疗药是口服还是打针；TC、TCHP 等方案名；乳房切除术后怎么做乳腺 X 线摄影；胸壁和疤痕处复发的表现；脊髓受压的症状；他莫昔芬和不正常阴道出血；内分泌治疗具体用几年、能降低多少风险。
- **两份随访指南只读了摘要**：全文在期刊网站上，版权属于学会，没有下载。
- **费用和报销**：这次没有写。
