# 核对记录：胃癌

> 对象：`en.md`（英文主版本，2026-12-25 草稿）、`zh-Hans.md`、`regions/SG.md`、`regions/SG.zh-Hans.md`、`regions/US.md`、`regions/US.zh-Hans.md`
>
> 做法：每一句话都找到原文依据；找不到的，或者是我们自己归纳、合并、加上的说明，单独列出来，请审核者确认。
>
> 原文都是 2026-12-25 下载、读的。NCI 的胃癌网页是分开的几页（不是一份 PDQ 患者版），更新日期各不相同，见 `en.md` 开头的来源清单。给医生看的那份是 Gastric Cancer Treatment (PDQ®)–Health Professional Version，2025-02-21 更新。

## 核对了多少

- **360 条**关键说法、药名和数字，用程序在原文里逐条查（先把大小写、空白和标点统一）。
  - **336 条**直接找到。
  - **24 条**按我们的写法没有直接匹配，逐条回到原文上下文里读过：
    - 12 条是措辞不同，意思一样（比如原文写 "Nearly all"，我查的是 "Almost all"；年报里的 1713 没有千分位逗号）。
    - 9 条在另一页原文里（比如「晚期能治但很少能治好」在 NCI 的生存率那一页，不在分期治疗那一页）。其中 1 条让我发现一处来源标注不全，已经补上（「主要的治疗方式」的来源行加了 Stomach Cancer Treatment by Stage）。
    - 2 条是我们自己合并或简化的写法，原文没有一模一样的话，列在下面「请审核者确认的地方」第 1、3 条。
    - 1 条（「5 年以后要另找复查办法」）只在指南的图里，图是图片，没有文字层，是放大以后用眼睛读的。
- **8 个**新加坡按分期的 5 年生存率：先把横排的表转正、放大读数，再到对应那一页的文字层里查可信区间，每个都恰好出现一次，前一行就是读到的数字。
- **表里的数字又按行核对了一遍**。原因是：像 4.4、8.7 这样的短数字，在几十万字的报告里随便就能匹配上，光靠程序查「有没有」不算数。所以年报表 1.1.2、表 2.3.1、表 3.1.1、表 3.2.1 和专刊表 9.2.3 里用到的每个数字，都把「Stomach」那一行打印出来，对着行读的。
- **世卫组织基本药物清单**：页面提到的 23 种药，逐个在清单里查了有没有、列的是哪些癌。清单全文里搜「stomach」「gastric」，一处都没有。
- **日本胃癌学会指南的两张复查图**（图 10、图 11）：下载的图片和论文 XML 里登记的校验值一致；写完以后又重新看了一遍图，和页面上的表一致。
- 没有查不到依据还留在页面上的说法。查不到的都没写，见下面「找不到依据，所以没写」。
- 中文版和英文版里的百分数、年份、人数，用程序比对过，一致。
- 六个内容文件的 YAML 都能解析，折叠块的开合标签成对，相对链接和页内链接都能打开。

## 主版本「开头」和「还能活多久」：对得上的

| 段落 | 我们写的（摘要） | 原文依据 |
|---|---|---|
| 开头 | 胃癌也叫 gastric cancer，长在胃内壁的细胞里；胃在上腹部，消化食物 | NCI，What Is Stomach Cancer?："Stomach (gastric) cancer is cancer that starts in the cells lining the stomach"；"an organ on the left side of the upper abdomen that digests food" |
| 开头 | 几乎都是腺癌，从胃最里面一层、分泌黏液的细胞长出来 | 同上："Nearly all stomach cancers are adenocarcinomas"；"begins in the mucus-producing cells in the innermost lining of the stomach" |
| 开头 | 胃食管结合部癌；治法可能像胃癌，也可能像食管癌 | 同上："forms in the area where the esophagus meets the gastric cardia. GEJ may be treated similarly to stomach cancer or esophageal cancer"（简化，见确认第 1 条） |
| 开头 | 胃肠道间质瘤、神经内分泌肿瘤、淋巴瘤也会长在胃里，本页不讲 | 同上，「Types of stomach cancer」之后的几段 |
| 还能活多久 · 开头 | 想知道病有多严重、活下来的机会；想知道多少由你决定 | NCI，Understanding Cancer Prognosis |
| 简单地说 | 最关键的是分期 | NCI，Stomach Cancer Survival Rates and Prognosis：预后取决于分期和总体健康 |
| 简单地说 | 发现得早，恢复的机会更大 | 同上："When stomach cancer is found early, there is a better chance of recovery" |
| 简单地说 | 癌还只在胃里：美国约十分之八；新加坡 I 期男性约十分之八、女性约十分之九 | SEER：局限期 78.1%（2016–2022）；新加坡专刊附录 E：I 期男性 81.4%、女性 90.1%（2013–2017） |
| 简单地说 | 常常发现得晚；早期通常没有症状 | NCI 生存率页："Stomach cancer is often advanced when it is diagnosed"；NCI，Stomach Cancer Symptoms："Early on, stomach cancer usually doesn't have symptoms" |
| 简单地说 | 美国约三分之一发现时已远处扩散；新加坡男性约十分之四发现时是 IV 期 | SEER：远处 35%；年报 2023，表 3.2.1：男性 IV 期 43.3%（2019–2023） |
| 简单地说 | 这时 5 年后还活着的不到十分之一 | SEER：远处 8.1%；新加坡附录 E：IV 期男性 4.1%、女性 4.4% |
| 简单地说 | 晚期能治，但很少能治好 | NCI 生存率页原话："At advanced stages, stomach cancer can be treated but is rarely cured" |
| 简单地说 | 晚期也有治疗：化疗、靶向治疗、免疫治疗，缓解梗阻、出血、疼痛 | NCI，Stomach Cancer Treatment by Stage，IV 期一节 |
| 简单地说 | 最了解你情况的医生最适合告诉你 | NCI 生存率页；NCI，Understanding Cancer Prognosis |
| 生存率在上升吗 | 美国：1975 年约 15/100，2000 年约 23/100，2018 年约 36/100 | SEER「Trends in Rates」数据表（SEER 8）：15.10%、23.37%、36.42% |
| 生存率在上升吗 | 新加坡男性：1973–1977 年约 5/100，2019–2023 年约 38/100 | 年报 2023，表 3.1.1：4.9%（3.6–6.4）、37.5%（34.9–40.2） |
| 生存率在上升吗 | 新加坡女性：最新报告没有；更早的报告是约 6/100 到约 35/100 | 专刊第 9.2 节原文："from 6.4% to 35.3% for females" |
| 生存率在上升吗 | 两地因胃癌去世的人都在减少 | 年报 2023 第 3.1 节：男性年龄标准化死亡率 26.2 → 4.4；SEER：死亡率 2015–2024 年平均每年降 2.0% |
| 生存率在上升吗 | 新加坡男性 I 期发现的比例从约 17/100 升到约 22/100 | 年报 2023，表 3.2.1：17.3%（2003–2007）、22.0%（2013–2017） |
| 生存率在上升吗 | 发现得早，本身会让生存时间看起来更长 | 专刊第 7.5 节（lead-time bias） |
| 生存率在上升吗 | 数字说的是几年前确诊的人，反映不了今天的治疗 | NCI，Understanding Cancer Prognosis："it takes years to see the benefit of new treatments and ways of finding cancer"；"may not be based on treatments being used today" |
| 生存率在上升吗 | 胃癌仍是比较难治的癌；新加坡登记处把它和肝癌、肺癌、胰腺癌一起列为生存较差的 | 年报 2023 第 2.2 节原文："cancers of the stomach, liver, lung, and pancreas had poorer survival outcomes overall" |
| 生存率在上升吗 | 日本、韩国的生存率比新加坡高，登记处说部分原因是全国内镜筛查发现得早 | 专刊第 9.2 节原文："lower than those in Japan and South Korea"；"partly attributable to the intense screening practice through national endoscopic screening programmes which led to early detection" |
| 生存率在上升吗 | 能手术的：手术前后化疗是标准选择之一；晚期：靶向治疗、免疫治疗；肿瘤检测；临床试验 | NCI 给医生的 PDQ，II、III 期治疗选择里列了 "Perioperative chemotherapy"；NCI 分期治疗页 IV 期一节（见确认第 5 条） |
| 分期 | 胃壁五层：黏膜、黏膜下层、肌层、浆膜下层、浆膜；从黏膜开始，往外层长 | NCI，Stomach Cancer Stages |
| 分期 | 0 到 IV 期的说明 | 同上（I 到 III 期是合并简化的，见确认第 3 条）；IV 期原话："lungs, liver, distant lymph nodes, and the tissue that lines the abdomen wall" |
| 分期 | 通常用 TNM；病理报告里可能会写；每期再细分 | 同上："usually uses the TNM staging system"；"IIIA, IIIB, and IIIC" |
| 其他因素 | 总体健康 | NCI 生存率页 |
| 其他因素 | 肠型、弥漫型；弥漫型长得快、扩散快、更难治 | NCI，What Is Stomach Cancer?："tend to grow and spread more quickly"；"harder to treat" |
| 其他因素 | 能不能手术切除；手术是以治愈为目标的标准治疗 | NCI 给医生的 PDQ："The standard form of curative therapy for gastric cancer is radical surgery" |
| 其他因素 | HER2 等肿瘤检测结果；对治疗的反应 | NCI，Stomach Cancer Diagnosis（生物标志物）；NCI，Understanding Cancer Prognosis："how you respond to treatment" |
| 现在能做的 | 四个问题 | NCI，Questions to Ask about Your Diagnosis，原句 |

## 主版本「治疗前要做哪些检查」和「怎么治」：对得上的

| 段落 | 我们写的（摘要） | 原文依据 |
|---|---|---|
| 检查 · 开头 | 弄清扩散到哪里叫分期；知道分期才能定治疗 | NCI，Stomach Cancer Diagnosis："The process of learning the extent of cancer in the body is called staging. It is important to know the stage of the stomach cancer to plan treatment" |
| 检查 | 上消化道内镜加活检；病理科医生；病理报告 | 同上，「Upper endoscopy with biopsy」 |
| 检查 | CT；PET-CT；MRI | 同上，分期检查列表（MRI 的造影剂没写，见确认第 8 条） |
| 检查 | 内镜超声 | 同上 |
| 检查 | 腹腔镜；腹壁小切口；取组织；用液体冲洗再取出来查细胞 | 同上："Small incisions (cuts) are made in the wall of the abdomen"；"A solution may be washed over the surface of the organs" |
| 检查 | 生物标志物：HER2、PD-L1、MSI、dMMR、肿瘤突变负荷、NTRK | 同上，「biomarker testing includes the following」 |
| 检查 | HER2 阳性可以用针对 HER2 的药 | MedlinePlus，HER2 Tumor Marker Test；NCI 分期治疗页 |
| 检查 | PD-L1 能帮助判断免疫治疗有没有用、怎么用最好 | MedlinePlus，PDL1 (Immunotherapy) Tests："not only decide whether immunotherapy will work, but how best to use immunotherapy" |
| 检查 | MSI、dMMR：DNA 复制出的错没被纠正；有一种免疫治疗药用于这类癌 | NCI 诊断页；NCI 分期治疗页（帕博利珠单抗，见确认第 9 条） |
| 检查 | 幽门螺杆菌：感染胃内壁的细菌；长期感染是胃癌的主要危险因素；活检标本可以查 | MedlinePlus，H. pylori Tests；NCI，Causes and Risk Factors："Chronic infection … is a major risk factor"；NCI 诊断页 |
| 检查 | 已扩散的病人应考虑查 HER2、dMMR 或 MSI、PD-L1 | NCI 给医生的 PDQ 原话："Patients with metastatic gastric adenocarcinoma should consider undergoing testing for HER2 amplification, defective mismatch repair (dMMR) … or microsatellite instability (MSI) …, along with programmed death ligand 1 (PD-L1)" |
| 检查 | 不能手术或复发时，问这些检查做了没有 | MedlinePlus HER2 页："can't be removed using surgery or has come back"（我们加的建议，见确认第 9 条） |
| 检查 | 应考虑多学科团队 | NCI 给医生的 PDQ："comprehensive staging and evaluation with a multidisciplinary team … should be considered" |
| 检查 | 验血查贫血，可能是胃出血的表现 | NCI 诊断页 |
| 第二意见 | 可以请另一位医生确认；需要带检查结果；第二位医生会看病理报告、切片、片子 | NCI 诊断页，「Getting a second opinion」 |
| 怎么治 · 开头 | 取决于分期、总体健康、你的意愿；和团队一起定；治疗计划包括什么 | NCI，Stomach Cancer Treatment，开头一段 |
| 治疗能做什么 | 把癌切掉：0 到 III 期以手术为主；小的早期肿瘤可以内镜下切 | NCI 分期治疗页；NCI 治疗页「Endoscopic mucosal resection」 |
| 治疗能做什么 | 术前化疗让肿瘤缩小；术后化疗、放疗杀掉剩下的癌细胞 | NCI 治疗页："shrink the tumor and reduce the amount of tissue that needs to be removed"；"kill any cancer cells that are left" |
| 治疗能做什么 | 化疗打进静脉或口服，能到全身；靶向、免疫治疗 | NCI 治疗页 |
| 治疗能做什么 | 这个阶段治疗是为了提高生活质量、让人舒服些 | NCI 分期治疗页："treatment meant to improve the quality of life"；"help a patient feel more comfortable"（见确认第 6 条） |
| 治疗能做什么 | 支架、激光打通梗阻；手术绕过梗阻；放疗或手术止血、止痛 | NCI 治疗页；NCI 分期治疗页最后一段 |
| 研究发现（折叠） | 手术前后化疗比单做手术活得长 | NCI 给医生的 PDQ：MRC-ST02 试验，"significantly higher overall survival" |
| 研究发现（折叠） | FLOT 比旧的方案活得长 | 同上：AIO-FLOT4 试验（具体月数没写，见确认第 7 条） |
| 研究发现（折叠） | 已扩散的：做化疗的平均多活几个月 | 同上原话："live for several months longer on average than patients who receive supportive care" |
| 研究发现（折叠） | 没有两个人是一样的 | NCI 生存率页："No two people are alike, and responses to treatment can vary greatly" |
| 主要治疗方式 | 内镜下切除；胃大部切除、全胃切除；脾可能一起切 | NCI 治疗页 |
| 主要治疗方式 | 化疗、放疗（体外）、靶向治疗、免疫治疗的定义 | NCI 治疗页，各小节原话改写 |
| 主要治疗方式 | 同步放化疗能让放疗效果更好 | NCI 分期治疗页："Giving chemotherapy at the same time as radiation therapy may help the radiation therapy work better" |
| 主要治疗方式 | HIPEC；还在研究；有些中心可以做 | NCI 治疗页 |
| 各期治疗 | 0 期、I 期、II 和 III 期、IV 期的选择 | NCI，Stomach Cancer Treatment by Stage，逐条对应 |
| 各期治疗 | IV 期：HER2 阴性用化疗加或不加纳武利尤单抗，或化疗加佐妥昔单抗；HER2 阳性用帕博利珠单抗加曲妥珠单抗加化疗 | 同上，IV 期一节 |
| 各期治疗 | 后续：化疗；雷莫西尤单抗；帕博利珠单抗（dMMR、MSI-H、TMB-H）；德曲妥珠单抗（HER2 阳性） | 同上："Subsequent palliative therapy may include" |
| 胃手术后吃饭 | 少量多餐、改变吃的东西、饭后保持上身直立、营养师 | NCI，Coping with Stomach Cancer |
| 现在能做的 | 五个问题 | NCI，Questions to Ask about Your Treatment，原句 |

## 主版本「常用的药」和「治完以后怎么复查」：对得上的

| 段落 | 我们写的（摘要） | 原文依据 |
|---|---|---|
| 药 · 开头 | 单用或联合；联合通常比单药好，因为不同的药用不同方式杀癌细胞 | NCI 分期治疗页："These drugs may be given alone or in combination"；NCI 各联合方案页的固定说明 |
| 基本化疗药 | I 到 III 期的七种：氟尿嘧啶、亚叶酸、卡培他滨、奥沙利铂、顺铂、多西他赛、表柔比星 | NCI 分期治疗页，I 期和 II、III 期各列了同样的七种 |
| 基本化疗药 | 晚期另有：多柔比星、依托泊苷、伊立替康、紫杉醇、曲氟尿苷替匹嘧啶 | NCI 分期治疗页，IV 期一节 |
| 基本化疗药 | 世卫清单：是什么 | 世卫组织该清单的发布页原话："Essential medicines are those that satisfy the priority health care needs of a population" |
| 基本化疗药 | 清单没有把胃癌列为任何药的用途；多数基本药因别的癌在清单上 | 清单全文逐个查，见下面「世卫清单逐个查的结果」 |
| 联合方案 | FU-LV、TPF、XELIRI 的成分 | NCI，Drugs Approved for Stomach (Gastric) Cancer 列了这三个；成分见各自的 NCI 页 |
| 联合方案 | FOLFOX、CAPOX（XELOX）的成分 | NCI 各自的页（这些页写的用途是结直肠癌，见确认第 12 条） |
| 联合方案 | FLOT、ECF 的成分 | NCI 给医生的 PDQ："docetaxel, oxaliplatin, and 5-FU/leucovorin (FLOT)"；"epirubicin, cisplatin, and … fluorouracil (5-FU) (ECF)" |
| 联合方案 | 佐妥昔单抗加 CAPOX | NCI 给医生的 PDQ："Zolbetuximab plus CAPOX (capecitabine and oxaliplatin)" |
| 联合方案 | 日本术后用 S-1 是标准治疗；美国没有 | 日本胃癌学会指南："postoperative S-1 monotherapy as a standard of care"；NCI 给医生的 PDQ："an oral fluoropyrimidine not available in the United States" |
| 其他药（折叠） | 靶向：曲妥珠单抗、德曲妥珠单抗、佐妥昔单抗、雷莫西尤单抗、瑞戈非尼 | NCI 治疗页，「Targeted therapies used to treat stomach cancer include」 |
| 其他药（折叠） | 免疫：纳武利尤单抗、帕博利珠单抗；美国批准的清单里还有度伐利尤单抗、替雷利珠单抗 | NCI 治疗页；NCI，Drugs Approved for Stomach (Gastric) Cancer |
| 其他药（折叠） | 美国的商品名 | NCI，Drugs Approved for Stomach (Gastric) Cancer |
| 复查 · 开头 | 一些检查会重复做；CEA、CA 19-9；升高可能是复发 | NCI 治疗页，「Follow-up testing」 |
| 复查 · 开头 | 复发可能在胃、淋巴结，或肝、肺、骨 | NCI，Stomach Cancer Stages，「Recurrent stomach cancer」 |
| 复查时间表 | NCI 没有给胃癌的复查时间表 | 读了 NCI 的治疗页、分期治疗页和给医生的 PDQ，都没有 |
| 复查时间表 | I 期、II 到 III 期术后的时间表 | 日本胃癌学会指南 2025（第 7 版），图 10、图 11，见下面「复查时间表是怎么读的」 |
| 复查时间表 | 原则上复查 5 年；之后还可能发现癌，要另找办法 | 同上原文："In principle, follow-up for 5 years after surgery is required"；图注："Other surveillance programs should be sought beyond the 5th year" |
| 复查时间表 | 内镜切除后：每年一次内镜；有些人每年一到两次内镜加腹部超声或 CT；查幽门螺杆菌，有就清除；需要长期随访 | 同上，「Treatments after eCuraA or eCuraB」 |
| 复查时间表 | 指南自己说证据很少 | 同上原文："There is little evidence that it can be expected to prolong survival"；"there is little evidence of appropriate follow-up tests and follow-up intervals" |
| 复查计划 | 应该拿到一份复查计划；治疗小结；和病历放一起 | NCI，Follow-Up Medical Care |
| 复查计划 | 每次告诉医生新的症状、体重变化；新症状不一定是复发 | 同上 |
| 复查计划 | 不要等的症状 | NCI，Stomach Cancer Symptoms（晚期胃癌的症状）；MedlinePlus 幽门螺杆菌页（胃出血的表现）。见确认第 17 条 |
| 自己能做的 | 戒烟、少喝酒、均衡饮食、多活动；问营养师；开始锻炼前先问医生 | NCI，Follow-Up Medical Care |
| 现在能做的 | 三个问题 | NCI，Follow-Up Medical Care，原句 |

## 新加坡补充：对得上的

| 段落 | 我们写的 | 原文依据 |
|---|---|---|
| 有多常见 | 男性第八，2019–2023 年 1,713 人 | 年报 2023，表 1.1.2：男性第 8 位，Stomach，1713，3.8% |
| 有多常见 | 女性不在前十；2013–2017 年第九，1,147 人 | 年报 2023，表 1.1.2（女性前十里没有胃癌）；专刊第 9.2 节："the ninth among females (1,147 cases…)" |
| 有多常见 | 1968–1972 年男女都在前三 | 专刊第 9.2 节："once among the top three leading cancers for both genders in 1968-1972" |
| 发现时是第几期 | 男性 2019–2023：27.1 / 10.8 / 18.9 / 43.3 | 年报 2023，表 3.2.1，Stomach 一行（AJCC 8） |
| 发现时是第几期 | 所有病人 2017：28.3 / 13.5 / 21.1 / 37.1 | 专刊表 9.2.3，2017 年一行（「所有病人」是我们推断的，见确认第 19 条） |
| 按分期的生存率 | 八个数字 | 专刊附录 E1、E2，见下面的表 |
| 所有分期合在一起 | 男性 37.5%（2019–2023）；女性 35.3%（2013–2017） | 年报 2023，表 2.3.1 和表 3.1.1；专刊第 9.2 节 |
| 生存率在上升吗 | 男性历年八个数字 | 年报 2023，表 3.1.1，Stomach 各行，逐行读的 |
| 生存率在上升吗 | 女性 6.4% → 35.3%；「中等程度」 | 专刊第 9.2 节："moderate improvements in the five-year ASRS … from 4.8% in 1973-1977 to 32.2% in 2013-2017 for males and from 6.4% to 35.3% for females" |
| 生存率在上升吗 | 男性发病率 37.9 → 8.7，不到四分之一；死亡率 26.2 → 4.4 | 年报 2023 第 3.1 节原文和表 3.1.1 |
| 生存率在上升吗 | 男性 I 期 17.3% → 22.0%，IV 期 53.8% → 42.5% | 年报 2023，表 3.2.1（2003–2007 用 AJCC 6，2013–2017 用 AJCC 7，登记处说这两版大致可比） |
| 生存率在上升吗 | 生存率上升也可能来自发现得早；要和发病、死亡的变化一起看 | 专刊第 7.5 节："lead-time bias"；"trends in survival must be interpreted in conjunction with trends in incidence and mortality rates" |
| 关于这些数字 | 分期手册版本；第 8 版不能和前两版比 | 专刊第 4 章；年报 2023 脚注 7 |
| 关于这些数字 | 15 岁及以上 | 专刊第 4 章；年报 2023 方法部分 |

## 美国补充：对得上的

| 段落 | 我们写的 | 原文依据 |
|---|---|---|
| 有多常见 | 排第 15 位；2026 年估计 31,510 人；男性多见；65 到 74 岁最多 | SEER，Stomach Cancer — Cancer Stat Facts |
| 发现时到了哪一步 | 约三分之一只在胃里，约三分之一已远处扩散 | SEER「Survival by Stage」：局限 32%，远处 35% |
| 按分期的生存率 | 局限 32% / 78.1%；区域 23% / 39.0%；远处 35% / 8.1%；不明 9% / 33.6%；合计 39.8% | 同上，表里逐格读的；SEER 21（不含伊利诺伊州），2016–2022 |
| 三档和 I 到 IV 期 | 局限有时被称为 1 期 | SEER 原话："sometimes referred to as stage 1" |
| 三档和 I 到 IV 期 | I 期可以有 1 到 2 个淋巴结，SEER 算区域 | NCI，Stomach Cancer Stages（我们推出来的，见确认第 22 条） |
| 生存率在上升吗 | 历年八个数字 | SEER「Trends in Rates」数据表：15.10、15.89、20.33、23.37、25.92、31.14、33.96、36.42，四舍五入到一位小数 |
| 生存率在上升吗 | 比 1975 年高了一倍多 | 我们算的：36.42 ÷ 15.10 ≈ 2.4 |
| 生存率在上升吗 | 死亡率 2015–2024 平均每年降 2.0%；新发病率 2014–2023 平均每年升 1.1% | SEER「Trends in Rates」原文 |
| 关于这些数字 | 相对生存率的定义；SEER 21、SEER 8；2026 年是估计 | SEER 页面说明；SEER，Registry Groupings："SEER 8 - Available for cases diagnosed from 1975" |

## 请审核者确认的地方

下面这些，是我们归纳、合并、简化，或者自己加上的。原文里没有一模一样的话，请医生或药师看一下说得对不对。

**开头和「还能活多久」**

1. **胃食管结合部癌**：原文说的是食管和「贲门」（胃最上面一小段）相接的地方，我们简化成「食管和胃相接的地方」。
2. **「简单地说」里的对应关系**：把美国 SEER 的「局限期」和新加坡的「I 期」放在一起说，两者不是一回事（见第 22 条）。「大约十分之八」「不到十分之一」是我们把 78.1%、81.4%、8.1%、4.1%、4.4% 化成的说法。
3. **分期表是合并简化的**。NCI 把 I 期分成 IA、IB，II 期分成 IIA、IIB，III 期分成 IIIA、IIIB、IIIC，每一小期有好几种情况。我们每期只写了「比如……」。其中 II 期的「3 到 15 个淋巴结」是把 IIA 的 3 到 6 个和 IIB 的 7 到 15 个合在一起写的。请确认没有写错，也请判断这样简化会不会误导。
4. **「还有哪些因素会影响前景」**：NCI 讲胃癌生存率的那一页只列了分期和总体健康。肠型和弥漫型、能不能手术、肿瘤检测结果、对治疗的反应，是我们从 NCI 别的页面合进来的。「手术是以治愈为目标的标准治疗」改写自给医生看的那份的 "The standard form of curative therapy for gastric cancer is radical surgery"。
5. **「治疗上的变化」一段**：「手术前后化疗现在是标准选择之一」，依据是 NCI 给医生的那份把 "Perioperative chemotherapy" 列在 II、III 期的治疗选择里（没有标「研究中」）。「现在」两个字是我们加的。靶向治疗、免疫治疗「现在也在 NCI 列出的选择里」同理。
6. **「这个阶段，治疗是为了提高生活质量、让人舒服些」**：NCI 原文用的词是 palliative（姑息）。我们没用这个词，直接写了它的意思。请确认这样写对病人和家属是不是合适。
7. **「治疗有多大帮助」折叠块**：三条都出自 NCI 给医生的那份。FLOT 试验的具体数字（中位生存 50 个月对 35 个月）有意没写，怕被当成对个人的预测。请确认这三条的方向没有说错，以及只说方向是不是妥当。

**检查**

8. **检查清单有删减**：NCI 还列了钡餐（barium swallow）；MRI 一条提到造影剂（gadolinium）。我们没写。大便潜血、肿瘤标志物在诊断阶段的用法，原文没有明确说，也没写。
9. **生物标志物**：「有一种免疫治疗药用于这类癌」指帕博利珠单抗，是我们根据分期治疗页写的概括。「如果你的癌不能手术切除，或者复发了，问一问这些检查做了没有」是我们加的建议：NCI 给医生的那份说的是「已转移的病人应考虑检测」，MedlinePlus 说的是「不能手术或复发」时查 HER2。NCI 给医生的那份还提到佐妥昔单抗要先查 CLDN18.2，页面上没有写这项检查，请判断要不要加。

**药**

10. **世卫组织基本药物清单（第 24 版，2025）没有把胃癌列为任何一种药的用途**。清单全文搜「stomach」「gastric」，一处都没有。这是如实报告，不是漏查。表里「在，用于别的癌」一栏，以及「如果被告知没有，问为什么、用什么代替」这句建议，是我们写的。**请药师判断**：对一个清单上并没有列胃癌的药，这样的建议是否合适。
11. **纳武利尤单抗**：清单上只作为帕博利珠单抗治黑色素瘤的「可替代药」出现。页面写的是「曲妥珠单抗和帕博利珠单抗因别的癌在清单上」，没有把纳武利尤单抗算进去。曲妥珠单抗在清单上只列了 HER2 阳性乳腺癌。
12. **联合方案的名字**：NCI 的「胃癌批准用药」页只列了 FU-LV、TPF、XELIRI 三个联合方案。FLOT、ECF 没有 NCI 的单独页面，成分和用于胃癌是从给医生的那份里读的。FOLFOX、CAPOX、XELOX 有 NCI 页面，但那些页面写的用途是结直肠癌（并说明也可能用于别的癌）；它们用于胃癌，依据也是给医生的那份（CAPOX、mFOLFOX6）。ECX、mFOLFOX6 这两个名字页面上没有写。请药师确认表里七个方案的成分。
13. **S-1（替吉奥）**：日本指南说术后单用 S-1 是标准治疗；NCI 给医生的那份说美国没有这种药。中文名「替吉奥」是我们加的，原文里没有，请药师确认。
14. **所有药和检查的中文名**都是我们写的，英文原文里没有，请药师逐个确认：氟尿嘧啶、亚叶酸（亚叶酸钙）、卡培他滨、奥沙利铂、顺铂、多西他赛、表柔比星、多柔比星、依托泊苷、伊立替康、紫杉醇、曲氟尿苷替匹嘧啶、曲妥珠单抗、德曲妥珠单抗、佐妥昔单抗、雷莫西尤单抗、瑞戈非尼、纳武利尤单抗、帕博利珠单抗、度伐利尤单抗、替雷利珠单抗。

**复查**

15. **复查时间表来自日本的指南**。日本胃癌发现得早、手术做法也有自己的特点，这个时间表不一定适合别的国家。页面上已经写明「这是一个国家的一份指南」。欧洲（ESMO）和美国（NCCN）的指南没有查到可以读的全文：ESMO 的全文页面要过人机验证，我们没有绕过去，PubMed 上也没有摘要。**请医生判断**：只给日本的时间表是否合适，新加坡的医院实际按哪一份。
16. **时间表里的简化**：图里的 "PS"（体力状况）写成了「一般情况」；"annual or biannual" 写成了「每年一到两次」；eCuraA、eCuraB 两种情况（内镜切除得够不够彻底）写成了「有些人」。图注里「有需要时再考虑」的检查（胸片、钡餐、肠镜、骨扫描、PET）没有列出来。
17. **「不要等到下次复查」的症状清单**：NCI 没有专门列胃癌复发的症状。这七条来自 NCI 的「晚期胃癌的症状」，其中「黑便或柏油样便」「呕血」来自 MedlinePlus 幽门螺杆菌页里讲溃疡出血的部分。请医生确认这张清单用在复查阶段是否合适，有没有漏的。
18. **胃手术后吃饭**：只用了 NCI 的 Coping with Stomach Cancer 一页。倾倒综合征、维生素 B12 缺乏、贫血这些，在我们读的原文里没有找到够用的说明，没有写。请医生判断是不是应该补，以及用什么来源。

**新加坡**

19. **表 9.2.3 的「所有病人」**：专刊这张表没有写男女，我们根据人数（2017 年四期合计 407 人）推断是男女合计。
20. **女性的数字少**：年报 2023 的生存率表和分期表只列男女各自最常见的十种癌，胃癌不在女性的表里。所以女性的最新数字只到 2013–2017 年，出自专刊。页面上已写明。
21. **「2000 年前后以前升得快，之后大约十年变化不大，再往后又在上升」**是我们读表得出的描述（28.0 → 24.4 → 27.1 → 31.8 → 37.5），报告没有这样说。年报和专刊对同一时期男性的数字略有出入（4.9 对 4.8；31.8 对 32.2），页面用的是年报。历年各时期没有写成「确诊于」，因为报告没有说明。

**美国**

22. **三档和 I 到 IV 期的对应**是我们根据 NCI 的分期定义推出来的：I 期可以包括 1 到 2 个淋巴结受累，这在 SEER 里算「区域」。「区域大多是 II 期或 III 期」「远处接近 IV 期」也是我们的概括。
23. **「比 1975 年高了一倍多」**是我们算的。按分期的数字（SEER 21）和历年的数字（SEER 8）来自不同的登记处组合，页面上已写明不能直接比。

**其他**

24. NCI 的 What Is Stomach Cancer? 一页没有显示更新日期（网页元数据里是 2023-05-31），所以来源清单里这一条没有写 `source_updated`。
25. NCI 讲胃癌生存率的那一页自己也给了数字（5 年相对生存率 36%；局限、区域、远处分别 75%、35%、7%），比 SEER 页面现在的数字旧。我们用的是 SEER 页面的新数字，没有用这一组。

## 找不到依据，所以没写

- 胃手术后的倾倒综合征、维生素 B12 缺乏、长期营养问题（见第 18 条）。
- 「胃癌的生存率比很多别的癌低」这类比较：初稿里写过，没有找到能直接支持的原文，已删。保留的是新加坡登记处的原话（胃、肝、肺、胰腺癌生存较差）。
- 「哪里发现得早，哪里活下来的人就多」这种泛泛的说法：初稿里写过，已改成有出处的那一句（新加坡登记处对日本、韩国的说明）。
- ESMO、NCCN 的复查建议（见第 15 条）。
- MedlinePlus 的内镜检查页面（两个网址都打不开），内镜的说明只用了 NCI 的。
- 治疗费用、保险：按要求不写。

## 已摘录：新加坡全国按分期的 5 年生存率

来源：Singapore Cancer Registry 50th Anniversary Monograph – Appendices，附录 E1（男性）、E2（女性），「Stomach」，「All ages」一行，2013–2017 年，5 年相对生存率。括号里是 95% 可信区间。PDF 页码比印刷页码多 2。

| 分期 | 男性 | PDF 页 | 女性 | PDF 页 |
|---|---|---|---|---|
| I 期 | 81.4%（73.6–88.0） | 184 | 90.1%（82.1–96.1） | 224 |
| II 期 | 68.8%（58.5–77.8） | 185 | 75.9%（64.9–84.8） | 225 |
| III 期 | 39.1%（32.7–45.5） | 186 | 35.6%（28.6–42.9） | 226 |
| IV 期 | 4.1%（2.7–6.1） | 187 | 4.4%（2.6–6.8） | 227 |

### 统计口径

- 分期：2003 到 2009 年确诊的用 AJCC 第 6 版，2010 到 2017 年确诊的用第 7 版（专刊第 4 章）。
- 相对生存率用 Ederer II 方法算，用的是时期法（period approach），所以「2013–2017」指这几年间的生存情况，也算进了更早确诊的人。
- 统计 15 岁及以上的人。
- 「All ages」一行没有说明做过年龄标准化。

### 怎么核对的

1. 附录的表是横排的。先把这八页按 260 dpi 转成图片、转正、放大，用眼睛读「Stomach」「All ages」那一行。
2. 再用程序到每一页的文字层里查：可信区间那串字符在这一页恰好出现一次，它前一行就是读到的数字。八个都通过。
3. 每一页的标题（Appendix E1 … males／E2 … females）和分期（Stage I 到 IV）也在文字层里确认过。

## 世卫清单逐个查的结果

来源：WHO Model List of Essential Medicines – 24th List (2025)，第 8.2 节。清单的排版是两栏，按版面提取的文字里相邻几种药的用途会挨在一起；下面「清单列的癌」只写了能确定属于这种药的，不是全部。PDF 文件属性里的标题写的是第 23 版，但正文每页页眉都是「24th List (2025)」，以正文为准。

| 药 | 在不在清单上 | 清单列的癌（摘要） |
|---|---|---|
| 氟尿嘧啶 fluorouracil | 在 | 早期结肠癌、早期直肠癌、转移性结直肠癌、鼻咽癌等 |
| 亚叶酸钙 calcium folinate | 在 | 早期结肠癌、早期直肠癌、转移性结直肠癌、骨肉瘤等 |
| 卡培他滨 capecitabine | 在 | 早期结肠癌、早期直肠癌、转移性乳腺癌、转移性结直肠癌 |
| 奥沙利铂 oxaliplatin | 在 | 早期结肠癌、转移性结直肠癌 |
| 顺铂 cisplatin | 在 | 鼻咽癌、非小细胞肺癌、骨肉瘤、生殖细胞肿瘤等 |
| 多西他赛 docetaxel | 在 | 早期乳腺癌、转移性乳腺癌、转移性前列腺癌 |
| 多柔比星 doxorubicin | 在 | 乳腺癌、多种淋巴瘤、肉瘤等 |
| 依托泊苷 etoposide | 在 | 非小细胞肺癌、生殖细胞肿瘤、淋巴瘤等 |
| 伊立替康 irinotecan | 在 | 转移性结直肠癌、肾母细胞瘤、横纹肌肉瘤 |
| 紫杉醇 paclitaxel | 在 | 转移性乳腺癌、非小细胞肺癌、鼻咽癌、卡波西肉瘤等 |
| 曲妥珠单抗 trastuzumab | 在 | 早期和转移性 HER2 阳性乳腺癌 |
| 帕博利珠单抗 pembrolizumab | 在 | 宫颈癌、dMMR／MSI-H 的转移性结直肠癌、转移性非小细胞肺癌、转移性黑色素瘤 |
| 纳武利尤单抗 nivolumab | 只作为可替代药 | 转移性黑色素瘤（帕博利珠单抗的可替代药） |
| 表柔比星、曲氟尿苷替匹嘧啶、德曲妥珠单抗、雷莫西尤单抗、瑞戈非尼、佐妥昔单抗、度伐利尤单抗、替雷利珠单抗、替加氟（S-1 的成分） | 不在 | 清单全文里没有这些名字 |

## 复查时间表是怎么读的

来源：Japanese Gastric Cancer Association，Japanese gastric cancer treatment guidelines 2025 (7th edition)，Gastric Cancer 2026 年第 29 卷，开放获取（CC BY 4.0）。正文是从 Europe PMC 的全文 XML 里读的；图 10、图 11 是图片。

- **图 10（I 期术后）**：门诊检查、体力状况、体重，加上包含肿瘤标志物的验血：术后 1、6、12 个月，1.5、2、2.5、3、4、5 年。CT 和（或）超声：需要时做。内镜：需要时查残胃。
- **图 11（II 到 III 期术后）**：门诊检查和验血：术后 1、3、6、9、12、15、18、21、24 个月，2.5、3、3.5、4、4.5、5 年。CT 和（或）超声：6、12、18、24 个月，2.5、3、4、5 年。内镜：需要时查残胃。
- 两张图的图注：需要时再考虑胸片、胃造影、钡灌肠、肠镜、骨扫描、PET；5 年以后要另找监测办法。
- 页面上的表把这些时间点归纳成了「每 3 个月」「每 6 个月」「每年一次」，时间点本身没有改。

## 其他已有的数据（没写进页面）

- 新加坡年报 2023，表 1.1.2：2019–2023 年因胃癌去世，男性 896 人（男性癌症死亡第 6 位，5.5%），女性 598 人（第 8 位，4.4%）。
- 新加坡专刊第 9.2 节：2013–2017 年男性第 7 位（1,551 人，4.5%）；2017 年 58.2% 在 III 到 IV 期确诊，2008 年是 70%。
- 新加坡年报 2023，表 3.1.1 男性其余时期：1978–1982 年 9.3%，1988–1992 年 17.3%，2018–2022 年 37.5%。表 3.2.1：2008–2012 年四期分别是 17.2%、11.3%、24.8%、46.8%。
- SEER：2026 年估计死亡 10,740 人；占全部新发癌症 1.5%；确诊年龄中位数 68 岁；历年数据 2017 年是 38.52%（比 2018 年高，所以页面注明「每年会有一点上下波动」）。

## 还没做

- 副作用、每种药的单独页面、家人需要知道的幽门螺杆菌和遗传风险：主版本「接下来要写」里列了。
- 新加坡和美国以外的地区补充。
- 新加坡本地的胃癌治疗和复查指南（比如卫生部或各癌症中心的）：没有查。
- 医生和药师的审核：全部页面都还是草稿。
