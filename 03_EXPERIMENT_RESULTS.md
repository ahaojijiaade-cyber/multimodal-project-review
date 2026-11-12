# 实验历史、完整结果与解释

## 阅读边界与证据分级

本报告仅面向授权团队内部，审计日期为 2026-11-12（Asia/Shanghai）。本次只读取当前本地 Workspace，并写入 `docs/project_review/`；未连接服务器、未启动训练或评测、未安装依赖、未下载数据、未使用外部服务。服务器路径是已有记录中的引用，不代表本次确认服务器仍存在或节点仍可用。未复制模型权重、训练样本或截图到报告目录。

证据分为：**A：本次静态核查或从现存结构化文件复算；B：带运行/校验/完成标记的历史审计及结果快照；C：README 等历史文档报告；D：代码存在，但无相应完成证据；H：待验证假设；M：缺失。** A 不等于重新运行了模型，B 也不等于当前远端状态。指标单位统一说明：accuracy 的 0–1 数值转为百分数，绝对差用百分点，相对提升用差值除以明确基线。

当前 Git `main` 没有任何提交，`git ls-files` 为空。目录命名日期、文件修改时间和文档内部时间可形成线索，不能替代提交历史或证明个人作者身份。源码和导师快照混存，文件所有权、当前目录用户名及脚本生成行为均不能自动推导为个人原创。

本地索引覆盖 106 个顶层资料目录、1,512 个文件；23 份配置快照、83 份 README、2,334 个顶层 Python 函数/类定义。提取的 973 条指标记录包含多个层级的重复汇总，**不是 973 个实验**。文件与 SHA256、JSON 路径、符号行号在 `evidence/`，大权重、依赖包正文和无关凭证不参与内容分析。

## 统计边界

本次可追溯QEV十项主线14个已完成条件：9组训练后评测、5个直接评测条件。它是一个经人工归并的可比结果集合，不代表历史所有训练版本数。最新V22多分辨率是第15个研究条件，但没有本地最终成绩，不能加入完成数量。V22原始embedding直接评测只有最终均值审计引用，逐项最终结果未在当前本地snapshot齐备，证据强度低于完整scores集合。

## 主线实验总表

| 实验版本 | 改动/目的 | 数据规模 | 核心参数 | 指标 | 实际结果 | 比较解释 | 证据 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 官方WeMM/question_only | 直接评测 | 无新增训练 | 独立embedding；原生末token | 十项宏平均 | 62.2262% | 两query条件差异；不单列训练收益 | E02 |
| 官方WeMM/all_choices | 直接评测 | 无新增训练 | 独立embedding；原生末token | 十项宏平均 | 65.5382% | 两query条件差异；不单列训练收益 | E02 |
| qwen352b→JEV | QEV数据上的联合对比学习 | 49809 / dev1816 | 8卡；779步；以该run配置为准 | 十项宏平均 | 67.5642% | 不同初始化，非单个训练因素 | E02 |
| wemm2b→JEV | QEV数据上的联合对比学习 | 49809 / dev1816 | 8卡；779步；以该run配置为准 | 十项宏平均 | 68.3751% | 不同初始化，非单个训练因素 | E02 |
| v24→JEV | QEV数据上的联合对比学习 | 49809 / dev1816 | 8卡；779步；以该run配置为准 | 十项宏平均 | 69.7201% | 不同初始化，非单个训练因素 | E02 |
| v22→JEV | QEV数据上的联合对比学习 | 49809 / dev1816 | 8卡；779步；以该run配置为准 | 十项宏平均 | 69.3026% | 不同初始化，非单个训练因素 | E02 |
| 原始Qwen→QEV | 导师硬标签配方 | 49809 / dev1816 | global64；779步；262144像素 | 十项宏平均 | 72.7611% | 比较基线 | E03/E05 |
| 官方原版QEV | 直接评测 | 无新增训练 | 原生引擎；eval1638400像素 | 十项宏平均 | 74.3183% | 发布权重参照 | E03 |
| 官方QEV→公开配方继续训练 | 多分辨率、教师等组合 | 49917 / dev1816 | global16；3120步；继承QEV0.2.1 | 十项宏平均 | 74.3970% | 相对原版+0.0787pp；多因素，不归因单项 | E04/E06 |
| v22→QEV | 相同QEV配方，改初始化 | 49809 / dev1816 | 8×8；r8/16；779步；262144像素 | 十项宏平均 | 73.1399% | 对原始Qwen→QEV +0.3788pp | E01 |
| v24→QEV | 相同QEV配方，改初始化 | 49809 / dev1816 | 8×8；r8/16；779步；262144像素 | 十项宏平均 | 73.1065% | 对原始Qwen→QEV +0.3454pp | E01 |
| wemm2b→QEV | 相同QEV配方，改初始化 | 49809 / dev1816 | 8×8；r8/16；779步；262144像素 | 十项宏平均 | 72.6849% | 对原始Qwen→QEV -0.0762pp | E01 |
| v22原始embedding/全部选项 | 直接评测 | 无新增训练 | 原始17206步merged权重；候选独立编码 | 十项宏平均 | 61.9830% | 与QEV不同决策机制；不作纯初始化消融 | E26（均值完成快照） |
| v24原始embedding/全部选项 | 直接评测 | 无新增训练 | 原始17206步merged权重；候选独立编码 | 十项宏平均 | 66.9016% | 与QEV不同决策机制；不作纯初始化消融 | E26（均值完成快照） |

## 三初始化QEV与官方QEV逐项结果（%）

| 集合 | 官方QEV | V22→QEV | V24→QEV | 官方WeMM→QEV |
| --- | --- | --- | --- | --- |
| CV-Bench | 82.92 | 81.31 | 81.45 | 79.64 |
| BLINK | 66.60 | 66.70 | 67.33 | 64.52 |
| RealWorldQA | 72.67 | 73.51 | 73.01 | 71.48 |
| CharXiv | 74.44 | 72.74 | 71.80 | 68.80 |
| InfographicVQA | 85.66 | 83.61 | 84.84 | 85.66 |
| Mind2Web | 86.74 | 77.60 | 71.84 | 77.80 |
| Winoground | 83.38 | 81.12 | 82.12 | 80.75 |
| KIE (CORD+FUNSD) | 95.50 | 95.58 | 95.78 | 95.33 |
| Moderation (Hateful Memes) | 66.12 | 66.45 | 67.11 | 69.50 |
| R-Bench-M | 29.17 | 32.78 | 35.79 | 33.38 |
| 十项等权平均 | 74.32 | 73.14 | 73.11 | 72.68 |


## 定量差值与相对变化复算

以下只在同一套十项宏平均上算术比较；不将方案组合差值解释成单因素因果。

| 比较（新 / 基线） | 基线% | 新结果% | 绝对差pp | 相对变化% | 结论边界 |
| --- | --- | --- | --- | --- | --- |
| V22→QEV / 原始Qwen→QEV | 72.761088 | 73.139884 | +0.378796 | +0.520602 | 初始化组合比较；跨日CUDA构建不同 |
| V24→QEV / 原始Qwen→QEV | 72.761088 | 73.106520 | +0.345432 | +0.474748 | 初始化组合比较；非多seed结论 |
| V22→QEV / 官方QEV | 74.318308 | 73.139884 | -1.178424 | -1.585644 | 发布模型差距 |
| 公开配方继续训练 / 官方QEV | 74.318308 | 74.396998 | +0.078690 | +0.105882 | 继承已有QEV，多因素继续训练 |
| v22：QEV / JEV | 69.302584 | 73.139884 | +3.837300 | +5.537023 | 相同十项，训练目标与参数不同；不是单因素 |
| v24：QEV / JEV | 69.720121 | 73.106520 | +3.386400 | +4.857134 | 相同十项，训练目标与参数不同；不是单因素 |
| wemm2b：QEV / JEV | 68.375148 | 72.684871 | +4.309723 | +6.303055 | 相同十项，训练目标与参数不同；不是单因素 |

相对变化=(新−基线)/基线×100，绝对百分点差=新百分数−基线百分数。证据E01～E06，环境差异以各run记录为准。

## 结果解读：相同协议下能证明什么

QEV初始化三组中V22为73.139884%，V24为73.106520%，官方WeMM为72.684871%；原始Qwen硬标签QEV为72.761088%。V22对原始Qwen的绝对增益约0.379个百分点，相对约0.521%；V24约0.345个百分点，相对约0.475%。V22与V24仅差0.033个百分点，是单seed小差异，不能据此判断显式负例整体优劣。两者的早期embedding预训练是否含显式负例是初始化差异，不意味着后续JEV/QEV不使用候选干扰项。

官方原版QEV为74.318308%，V22仍落后1.178424个百分点；十项子集Index则为61.450560对63.539807，差2.089248。Index基于chance归一化、clipping及权重，并不是准确率的另一种写法。R-Bench-M在该记录中的权重0.5，因此它的大幅提高对Index和简单宏平均的影响不同。`complete:false`在这些十项文件中指完整十一项范围未满足；`selected_suite_complete:true`且缺失0表示所选十项确实完成，不能看到false就说训练或十项评测失败。

V22的Mind2Web为755/973，官方为844/973，净差89题；V24为699/973，净差145题。V22在官方独对的113题中有85题将gold排第二；V24相应为126/171。这支持优先排查竞争控件排序，但不能证明模型已正确读取全部文字。按原图目标宽度≤40像素分组，官方72.73%、V22 54.55%、V24 52.73%；有3～5步历史时为87.28%、75.80%、70.49%。分层有控件类型和任务难度混杂，不能把差值解释为历史长度或分辨率的因果效应。

V22的TYPE定位95.00%略高于官方94.17%，CLICK为75.03%对85.53%，SELECT为76.39%对87.50%。因此“整个网页理解能力全面弱”不够精确，主要净损失来自点击及候选细分。单项来源、样本规模、切片定义和配对统计在E10，未对973题做全量人工错误语义标注。

此前原始Qwen复现的额外分辨率推理显示：262144预算下原版35.66%、复现22.92%；655360下77.18%、64.03%；1638400下86.74%、74.61%。这属于改变测试预算、不训练的诊断，并不证明改变训练分辨率一定有效，更不能将旧复现组数字归给最新V22/V24。最新训练分辨率消融采用固定262144改为每样本从262144、1048576、1638400选一档；其他训练参数和评测代码保持一致。当前本地只有启动到10/779步的审计，最终分数缺失，必须等待完成记录。

74.396998%的公开配方继续训练组略高于官方74.318308%，绝对约0.078690个百分点，相对约0.1059%。它同时改变初始化继承、数据补充、教师、预算、batch和学习率，不构成某一个优化独立有效的证明。完整公开/私有榜单与“九项、七项均不降低”的联合目标仍缺证据。

## 数据与协议口径

## 数据契约与质量控制

### 大规模JSONL与Arrow

WeMM/JEV 主训练数据以 `query / positive / id / negatives` 为核心字段。query 是聊天消息列表或其 JSON 字符串，正例是答案字符串，negatives 是字符串列表；collator 决定图片读取路径、控制 token 和文档排列。仅保存一个模型权重文件不足以复现，query 的序列化、换行、system 指令和图片路径重定向都应纳入输入契约。转换脚本 `convert_finevision_to_train.py` 中的 `clean_question/image_path/main` 与 `vqav2_change_format/convert_dataset.py` 的 `detect_ext/write_image/main` 可核查转换及图片落地入口；它们本身不证明每个数据源已全量成功转换。

显式负样本混合采用精确关联而不是追加整份显式数据：对 `[parsed_query, positive]` 规范 JSON 计算 SHA256，再用该 key 关联负例。原始 4,404,773 行的 ID、顺序、query 与 positive 不变，仅增加 negatives。这样避免重复加入约242万条原样本，造成训练分布和 epoch 定义同时变化。规范化答案仅用于移除明显相同答案与屏蔽负例，不能识别所有同义正确答案。

历史完成记录为：显式源 2,418,601 行，其中 2,418,599 行可与混合基表匹配，2,372,972 行有可用显式负例，附加 6,367,291 个负例条目，移除 553 个规范化后与gold相同的负例。两行未关联记录原本因正例为空被拒绝，未追加回基表。证据在 E15 及同目录 audit/manifest/COMPLETE 文件；本次未重新读取远端百万行数据。对于仅显式源的分支，保留源 2,418,601 行，负例为 6,367,297 条，45,627 行没有可用负例；它与440w混合关联产物不是同一个数据集。

质量约束包括：冲突重复key阻止构建；移除空字符串、原文重复和规范化gold；完成后独立重读并剥离新增字段核对原始字段的有序哈希；Arrow 文件逐个哈希并核对行/列/负例条目。Arrow 是加速访问的物理表示，不应改变逻辑行。保留这些验证可将“数据写出了文件”和“训练确实读到相同数据”分开。

### 负例与候选策略

`candidate_sampling.build_candidates` 优先使用有效显式负例，否则从本地 batch 其他行的答案中抽取总共2～8个候选，排除相同ID与规范化相同答案，再打乱正确位置。显式分支可保留更多候选，后续部分实现支持2～10个。候选数上限不能跨版本猜测。独立编码损失的文档池与query候选列表并不一定完全同构；正例需排在各rank文档段前部，以正确计算全局positive offset。

### QEV数据及切分

主要初始化对照严格复用 49,809 train 与1,816 holdout：49,275 coverage训练样本加534个NLVR2样本。train SHA256 为 `6bac769c6ca58cba3f0ffd61a9d3cc99edcc25f0603fb2bb6fa43f3c1dd14bc4`，dev SHA256 为 `9185557d37117e8a64ff36a6237dc853c2f507a8415f8153e4848219dded7bb3`。训练检查 holdout标记与ID集合不相交。相同种子下复用样本顺序、固定顺序来源规则及选项排列，才可将后续变化归于指定因素。

官方QEV初始化的公开配方近似实验使用49,917训练样本：coverage仍49275，NLVR2为642，其中523样本使用发布的教师概率，119使用平滑gold。缺失内部4658 replay、1406个NLVR2配对及部分校准/筛选条件；这组从官方QEV0.2.1继续训练，既不能叫原始Qwen从头复现，也不能宣称完全重建原版权重。

### 评测数据不是同一个总体

导师九项为 A-OKVQA、EmbSpatial-Bench、ERQA、GQA、MMBench、MMStar、POPE、RealWorldQA、SpatialMQA。用户七项为 A-OKVQA、Visual7W、ScienceQA、AI2D、CV-Bench、SEED-Image、IconQA。两边A-OKVQA重复，合并可为15项，而非16项；但仍需保留两张表各自的宏平均定义。

早期QA10的七项带custom4，是将开放答案任务改造成自建四选一，99%左右并不等于官方开放式VQA质量。QEV十项则为CV-Bench、BLINK、RealWorldQA、CharXiv、InfographicVQA、Mind2Web、Winoground、KIE、Moderation、R-Bench-M，共10480题，排除MMMU-Pro vision。名称相同也可能split、行数、候选定义不同，例如旧CV-Bench记录2638行，QEV适配子集2038行，禁止直接相减。

## 历史版本及QA实验原表

### 历史快照：mcq_two_tables_20261029/snapshot/summary.json

来源：`mcq_two_tables_20261029/snapshot/summary.json`（原授权工作区，未上传）。文件内部记录完成275/322；本次提取275个数值单元格。可能包含导入的已完成结果，其provenance/source_sha256请在原文件检查。这里不将局部状态running解释为最终远端状态，也不对跨文件重复单元格累加计算实验数量。

| 版本/条件 | A-OKVQA-val | AI2D-test | CV-Bench-test | ChartQA-test-custom4 | DocVQA-val-custom4 | ERQA |
| --- | --- | --- | --- | --- | --- | --- |
| officialWeMM2B | 83.4061 | 71.1788 | 81.1271 | 98.4800 | 99.8691 | 33.6879 |
| officialWeMM2B_all_choices | 84.2795 | 75.9715 | 81.3330 | 95.5600 | 99.8878 | 39.0071 |
| v09E1 | 72.4891 | 62.3057 | 81.4540 | 96.5600 | 99.7757 | 30.8511 |
| v09E1_all_choices | 71.5284 | 63.7630 | 81.7212 | 89.4400 | 98.9905 | 35.4610 |
| v21_all_choices | 77.5546 | 67.7785 | 78.0460 | 94.6400 | 99.9626 | 36.8794 |
| v10E1 | 75.2838 | 73.3808 | 81.5998 | 94.1600 | 99.9813 | 41.1348 |
| v10E2 | 72.5764 | 72.3122 | 78.1575 | 96.2400 | 99.9626 | 36.5248 |
| v11E1 | 75.9825 | 73.0894 | 79.5283 | 93.8400 | 99.9439 | 40.7801 |
| v12E1 | 74.4978 | 72.3769 | 76.8174 | 93.5600 | 99.9252 | 38.6525 |
| v15 | 74.3231 | 72.0531 | 78.0854 | 93.8400 | 99.9065 | 40.4255 |
| v18 | 75.8952 | 73.1541 | 81.6818 | 95.2400 | 99.9626 | 39.3617 |
| v04 | 75.0218 | 缺失 | 缺失 | 缺失 | 缺失 | 37.2340 |
| v08 | 76.1572 | 缺失 | 缺失 | 缺失 | 缺失 | 38.2979 |
| v06 | 缺失 | 缺失 | 缺失 | 缺失 | 缺失 | 36.5248 |

| 版本/条件 | EmbSpatial-Bench | GQA | GQA-testdev-custom4 | IconQA-test-choose_txt | InfographicsVQA-val-custom4 | MMBench |
| --- | --- | --- | --- | --- | --- | --- |
| officialWeMM2B | 51.7792 | 85.0829 | 93.0355 | 76.2350 | 99.4645 | 84.3151 |
| officialWeMM2B_all_choices | 69.1510 | 84.5967 | 92.0735 | 80.1773 | 95.5016 | 84.6154 |
| v09E1 | 58.8960 | 82.0331 | 90.3880 | 77.1691 | 98.8933 | 76.9693 |
| v09E1_all_choices | 54.9454 | 81.1934 | 77.6594 | 72.8309 | 92.5384 | 76.8076 |
| v21_all_choices | 66.9655 | 81.6575 | 91.1353 | 73.0526 | 97.8222 | 79.6027 |
| v10E1 | 70.8322 | 80.6851 | 90.9127 | 78.5307 | 97.9650 | 81.4738 |
| v10E2 | 67.6940 | 79.0276 | 88.9490 | 78.1507 | 98.0364 | 81.2197 |
| v11E1 | 67.1897 | 80.8177 | 90.7457 | 78.7049 | 97.5723 | 81.4969 |
| v12E1 | 70.4959 | 76.8177 | 89.6088 | 74.6675 | 96.8226 | 80.2957 |
| v15 | 67.3858 | 77.1934 | 87.7246 | 76.4250 | 97.3224 | 81.3583 |
| v18 | 70.7201 | 75.0497 | 89.9507 | 78.2932 | 97.9293 | 81.1966 |
| v04 | 68.0303 | 81.4586 | 缺失 | 缺失 | 缺失 | 80.7115 |
| v08 | 68.0863 | 79.6464 | 缺失 | 缺失 | 缺失 | 80.6653 |
| v06 | 缺失 | 缺失 | 缺失 | 缺失 | 缺失 | 80.6422 |

| 版本/条件 | MME-RealWorld-en | MMStar | OK-VQA-val-custom4 | POPE | RealWorldQA | SEED-Image |
| --- | --- | --- | --- | --- | --- | --- |
| officialWeMM2B | 61.5994 | 60.4282 | 98.4939 | 89.8000 | 68.8663 | 75.0018 |
| officialWeMM2B_all_choices | 62.2559 | 60.0138 | 97.0472 | 89.8778 | 69.0355 | 77.1798 |
| v09E1 | 57.8254 | 53.0387 | 95.8779 | 90.1111 | 69.0355 | 72.5919 |
| v09E1_all_choices | 47.1261 | 51.7956 | 89.8533 | 88.7222 | 68.3587 | 71.8893 |
| v21_all_choices | 57.7110 | 54.7652 | 97.5030 | 89.7222 | 70.3892 | 74.2992 |
| v10E1 | 62.5270 | 54.8343 | 96.9877 | 88.2111 | 68.1895 | 75.0861 |
| v10E2 | 59.6510 | 55.6630 | 96.7499 | 85.4667 | 68.8663 | 74.9034 |
| v11E1 | 61.9848 | 55.3867 | 96.8490 | 87.4556 | 68.8663 | 74.9455 |
| v12E1 | 60.3499 | 53.8674 | 96.2346 | 85.2000 | 69.3739 | 74.3694 |
| v15 | 62.0357 | 55.4558 | 96.4328 | 87.0889 | 70.5584 | 74.5661 |
| v18 | 61.5104 | 54.6961 | 97.0868 | 84.7444 | 70.3892 | 75.1704 |
| v04 | 缺失 | 54.5580 | 缺失 | 89.5222 | 70.0508 | 缺失 |
| v08 | 缺失 | 53.8674 | 缺失 | 90.6000 | 69.5431 | 缺失 |
| v06 | 缺失 | 53.2459 | 缺失 | 缺失 | 69.7124 | 缺失 |

| 版本/条件 | ScienceQA-test | SpatialMQA | TextVQA-val-custom4 | Visual7W-Telling-test | VizWiz-val-custom4 |
| --- | --- | --- | --- | --- | --- |
| officialWeMM2B | 80.6885 | 42.1933 | 97.8800 | 87.0120 | 96.7585 |
| officialWeMM2B_all_choices | 84.0368 | 41.0781 | 96.2600 | 87.3260 | 95.6934 |
| v09E1 | 63.4049 | 45.2602 | 95.5600 | 84.2093 | 87.6592 |
| v09E1_all_choices | 67.3662 | 40.7063 | 90.3000 | 79.4937 | 68.6502 |
| v21_all_choices | 74.4871 | 36.2454 | 96.8000 | 83.3480 | 91.2480 |
| v10E1 | 77.0101 | 36.6171 | 96.8400 | 85.6891 | 92.7066 |
| v10E2 | 77.0573 | 34.7584 | 96.9600 | 84.5757 | 92.4520 |
| v11E1 | 77.0809 | 36.4312 | 96.7400 | 85.1586 | 92.9845 |
| v12E1 | 75.5482 | 32.7138 | 96.4200 | 84.9349 | 92.0815 |
| v15 | 76.0670 | 32.6208 | 97.0400 | 86.0127 | 92.7993 |
| v18 | 76.7979 | 34.3866 | 97.1200 | 86.2649 | 92.7298 |
| v04 | 缺失 | 33.2714 | 缺失 | 缺失 | 缺失 |
| v08 | 缺失 | 35.8736 | 缺失 | 缺失 | 缺失 |
| v06 | 缺失 | 缺失 | 缺失 | 缺失 | 缺失 |

本表为该文件自身协议下的百分数。缺失不等于0；同名集合不同split、custom4与官方任务不可直接相减。表中配置数据量/学习率没有在此summary记录时，回到版本config；不能从其他版本补猜。

### 历史快照：eval_v23_v25_mcq_20261101/snapshot/final/summary.json

来源：`eval_v23_v25_mcq_20261101/snapshot/final/summary.json`（原授权工作区，未上传）。文件内部记录完成30/30；本次提取30个数值单元格。可能包含导入的已完成结果，其provenance/source_sha256请在原文件检查。这里不将局部状态running解释为最终远端状态，也不对跨文件重复单元格累加计算实验数量。

| 版本/条件 | A-OKVQA-val | AI2D-test | CV-Bench-test | ERQA | EmbSpatial-Bench | GQA |
| --- | --- | --- | --- | --- | --- | --- |
| v23 | 79.2140 | 68.8795 | 83.2829 | 32.6241 | 66.0409 | 79.7348 |
| v25 | 81.6594 | 76.3277 | 86.1150 | 45.0355 | 70.3278 | 60.3094 |

| 版本/条件 | IconQA-test-choose_txt | MMBench | MMStar | POPE | RealWorldQA | SEED-Image |
| --- | --- | --- | --- | --- | --- | --- |
| v23 | 81.8714 | 78.9790 | 55.5249 | 90.1000 | 69.5431 | 73.3155 |
| v25 | 85.7505 | 80.5267 | 59.2541 | 77.7667 | 68.8663 | 73.9338 |

| 版本/条件 | ScienceQA-test | SpatialMQA | Visual7W-Telling-test |
| --- | --- | --- | --- |
| v23 | 66.2344 | 48.4201 | 86.0175 |
| v25 | 79.9576 | 46.8401 | 85.1752 |

本表为该文件自身协议下的百分数。缺失不等于0；同名集合不同split、custom4与官方任务不可直接相减。表中配置数据量/学习率没有在此summary记录时，回到版本config；不能从其他版本补猜。

### 历史快照：eval_v23_v25_mcq_20261101/snapshot/v03/summary.json

来源：`eval_v23_v25_mcq_20261101/snapshot/v03/summary.json`（原授权工作区，未上传）。文件内部记录完成2/30；本次提取2个数值单元格。可能包含导入的已完成结果，其provenance/source_sha256请在原文件检查。这里不将局部状态running解释为最终远端状态，也不对跨文件重复单元格累加计算实验数量。

| 版本/条件 | A-OKVQA-val |
| --- | --- |
| v23 | 79.2140 |
| v25 | 81.6594 |

本表为该文件自身协议下的百分数。缺失不等于0；同名集合不同split、custom4与官方任务不可直接相减。表中配置数据量/学习率没有在此summary记录时，回到版本config；不能从其他版本补猜。

### 历史快照：outputs/v24_two_query_eval_20261102/summary.json

来源：`outputs/v24_two_query_eval_20261102/summary.json`（原授权工作区，未上传）。文件内部记录完成6/30；本次提取6个数值单元格。可能包含导入的已完成结果，其provenance/source_sha256请在原文件检查。这里不将局部状态running解释为最终远端状态，也不对跨文件重复单元格累加计算实验数量。

| 版本/条件 | A-OKVQA-val | ERQA | EmbSpatial-Bench | GQA | MMBench |
| --- | --- | --- | --- | --- | --- |
| v24_question_only | 66.0262 | 缺失 | 缺失 | 缺失 | 缺失 |
| v24_all_choices | 81.7467 | 43.9716 | 71.5887 | 59.4254 | 82.9060 |

本表为该文件自身协议下的百分数。缺失不等于0；同名集合不同split、custom4与官方任务不可直接相减。表中配置数据量/学习率没有在此summary记录时，回到版本config；不能从其他版本补猜。

### 历史快照：outputs/v27_native_letters_eval_20261102/summary.json

来源：`outputs/v27_native_letters_eval_20261102/summary.json`（原授权工作区，未上传）。文件内部记录完成1/15；本次提取1个数值单元格。可能包含导入的已完成结果，其provenance/source_sha256请在原文件检查。这里不将局部状态running解释为最终远端状态，也不对跨文件重复单元格累加计算实验数量。

| 版本/条件 | A-OKVQA-val |
| --- | --- |
| v27_native_letters | 80.1747 |

本表为该文件自身协议下的百分数。缺失不等于0；同名集合不同split、custom4与官方任务不可直接相减。表中配置数据量/学习率没有在此summary记录时，回到版本config；不能从其他版本补猜。

### 历史快照：eval_v23_allchoices_20261101/snapshot/summary.json

来源：`eval_v23_allchoices_20261101/snapshot/summary.json`（原授权工作区，未上传）。文件内部记录完成1/15；本次提取1个数值单元格。可能包含导入的已完成结果，其provenance/source_sha256请在原文件检查。这里不将局部状态running解释为最终远端状态，也不对跨文件重复单元格累加计算实验数量。

| 版本/条件 | A-OKVQA-val |
| --- | --- |
| v23_all_choices | 76.5066 |

本表为该文件自身协议下的百分数。缺失不等于0；同名集合不同split、custom4与官方任务不可直接相减。表中配置数据量/学习率没有在此summary记录时，回到版本config；不能从其他版本补猜。


## 训练配置逐份登记

### 配置快照 epoch2_continuations/reference/v09/config.json

`epoch2_continuations/reference/v09/config.json`（原授权工作区，未上传）

```json
{
  "dataset_rows": 4404773,
  "world_size": 8,
  "global_batch_size": 256,
  "per_device_batch_size": 32,
  "num_epochs": 1,
  "max_pixels": 262144,
  "learning_rate": 3e-05,
  "lora_r": 32,
  "gradcache_mini_batch_size": 16
}
```

配置证明版本设置，不单独证明正式训练完成。snapshot/reference中的值只属于该快照，不自动代表目录外另一个同名版本；如记录为空，说明本次摘要白名单未提取到字段，需直接读原文件，不能据此认定没有配置。完整提取内容见config_index.json。基线、最终成绩或运行环境未在同run闭环时标记待补，禁止按版本编号推定单变量。

### 配置快照 epoch2_continuations/reference/v10/config.json

`epoch2_continuations/reference/v10/config.json`（原授权工作区，未上传）

```json
{
  "dataset_rows": 4404773,
  "world_size": 8,
  "global_batch_size": 256,
  "per_device_batch_size": 32,
  "max_pixels": 262144,
  "learning_rate": 3e-05,
  "gradcache_mini_batch_size": 8
}
```



### 配置快照 epoch2_continuations/reference/v11/config.json

`epoch2_continuations/reference/v11/config.json`（原授权工作区，未上传）

```json
{
  "dataset_rows": 4404773,
  "world_size": 8,
  "global_batch_size": 256,
  "per_device_batch_size": 32,
  "max_pixels": 262144,
  "learning_rate": 3e-05,
  "gradcache_mini_batch_size": 8
}
```



### 配置快照 explicit_pair_variants_20261101/snapshot/v26/config.json

`explicit_pair_variants_20261101/snapshot/v26/config.json`（原授权工作区，未上传）

```json
{
  "route": "answer_question",
  "dataset_rows": 2418601,
  "world_size": 8,
  "global_batch_size": 256,
  "per_device_batch_size": 32,
  "num_epochs": 1,
  "max_pixels": 262144,
  "learning_rate": 3e-05,
  "lora_r": 32,
  "gradcache_mini_batch_size": 8
}
```



### 配置快照 explicit_pair_variants_20261101/snapshot/v27/config.json

`explicit_pair_variants_20261101/snapshot/v27/config.json`（原授权工作区，未上传）

```json
{
  "route": "letters",
  "dataset_rows": 2418601,
  "world_size": 8,
  "global_batch_size": 256,
  "per_device_batch_size": 32,
  "num_epochs": 1,
  "max_pixels": 262144,
  "learning_rate": 3e-05,
  "lora_r": 32,
  "gradcache_mini_batch_size": 8
}
```



### 配置快照 jev_qevdata_20261111/experiment.json

`jev_qevdata_20261111/experiment.json`（原授权工作区，未上传）

```json
{
  "world_size": 8,
  "settings摘要": {
    "epochs": 1,
    "global_batch": 64,
    "train_pixels": 262144,
    "lora_rank": 8
  }
}
```



### 配置快照 qev_author_recipe_20261110/audit/experiment.json

`qev_author_recipe_20261110/audit/experiment.json`（原授权工作区，未上传）

```json
{
  "settings摘要": {
    "epochs": 1,
    "global_batch": 16,
    "adapter_lr": 0.0001,
    "lora_rank": 8
  }
}
```



### 配置快照 qev_v22_resolution_20261112/experiment.json

`qev_v22_resolution_20261112/experiment.json`（原授权工作区，未上传）

```json
{
  "settings摘要": {
    "epochs": 1,
    "global_batch_size": 64,
    "batch_size": 8,
    "train_pixels": 262144,
    "train_pixel_budgets": [
      262144,
      1048576,
      1638400
    ],
    "adapter_lr": 0.0004,
    "lora_rank": 8
  }
}
```



### 配置快照 v10_v08_px512/config.json

`v10_v08_px512/config.json`（原授权工作区，未上传）

```json
{
  "dataset_rows": 4404773,
  "world_size": 8,
  "global_batch_size": 256,
  "per_device_batch_size": 32,
  "max_pixels": 262144,
  "learning_rate": 3e-05,
  "gradcache_mini_batch_size": 8
}
```



### 配置快照 v11_vit_lora/config.json

`v11_vit_lora/config.json`（原授权工作区，未上传）

```json
{
  "dataset_rows": 4404773,
  "world_size": 8,
  "global_batch_size": 256,
  "per_device_batch_size": 32,
  "max_pixels": 262144,
  "learning_rate": 3e-05,
  "gradcache_mini_batch_size": 8
}
```



### 配置快照 v12_v10_lr1e5/snapshot_v10/config.json

`v12_v10_lr1e5/snapshot_v10/config.json`（原授权工作区，未上传）

```json
{
  "dataset_rows": 4404773,
  "world_size": 8,
  "global_batch_size": 256,
  "per_device_batch_size": 32,
  "max_pixels": 262144,
  "learning_rate": 3e-05,
  "gradcache_mini_batch_size": 8
}
```



### 配置快照 v13_v09_lr1e5/snapshot_v09/config.json

`v13_v09_lr1e5/snapshot_v09/config.json`（原授权工作区，未上传）

```json
{
  "dataset_rows": 4404773,
  "world_size": 8,
  "global_batch_size": 256,
  "per_device_batch_size": 32,
  "num_epochs": 1,
  "max_pixels": 262144,
  "learning_rate": 3e-05,
  "lora_r": 32,
  "gradcache_mini_batch_size": 16
}
```



### 配置快照 v14_v09_vit_lora/snapshot_v09/config.json

`v14_v09_vit_lora/snapshot_v09/config.json`（原授权工作区，未上传）

```json
{
  "dataset_rows": 4404773,
  "world_size": 8,
  "global_batch_size": 256,
  "per_device_batch_size": 32,
  "num_epochs": 1,
  "max_pixels": 262144,
  "learning_rate": 3e-05,
  "lora_r": 32,
  "gradcache_mini_batch_size": 16
}
```



### 配置快照 v16_v09_lengthclean432w/config.json

`v16_v09_lengthclean432w/config.json`（原授权工作区，未上传）

```json
{
  "dataset_rows": 4326047,
  "world_size": 8,
  "global_batch_size": 256,
  "per_device_batch_size": 32,
  "num_epochs": 1,
  "max_pixels": 262144,
  "learning_rate": 3e-05,
  "lora_r": 32,
  "gradcache_mini_batch_size": 16
}
```



### 配置快照 v17_eval_v02/reports/config.json

`v17_eval_v02/reports/config.json`（原授权工作区，未上传）

```json
{}
```



### 配置快照 v17_mentor_v139_exact/config.json

`v17_mentor_v139_exact/config.json`（原授权工作区，未上传）

```json
{
  "dataset_rows": 2419546,
  "world_size": 8,
  "global_batch_size": 256,
  "per_device_batch_size": 32,
  "num_epochs": 1,
  "max_pixels": 50176,
  "learning_rate": 3e-05,
  "gradcache_mini_batch_size": 16
}
```



### 配置快照 v18_v10_mentor_plus4/reports/config.json

`v18_v10_mentor_plus4/reports/config.json`（原授权工作区，未上传）

```json
{
  "dataset_rows": 3043646,
  "world_size": 8,
  "global_batch_size": 256,
  "per_device_batch_size": 32,
  "num_epochs": 1,
  "max_pixels": 262144,
  "learning_rate": 3e-05,
  "lora_r": 32,
  "gradcache_mini_batch_size": 8
}
```



### 配置快照 v19_v17_px512/config.json

`v19_v17_px512/config.json`（原授权工作区，未上传）

```json
{
  "dataset_rows": 2419546,
  "world_size": 8,
  "global_batch_size": 256,
  "per_device_batch_size": 32,
  "num_epochs": 1,
  "max_pixels": 262144,
  "learning_rate": 3e-05,
  "gradcache_mini_batch_size": 16
}
```



### 配置快照 v22_v24_embedding_direct_20261112/experiment.json

`v22_v24_embedding_direct_20261112/experiment.json`（原授权工作区，未上传）

```json
{
  "max_pixels": 1638400
}
```



### 配置快照 v30_v23_data_only_20261102/snapshot/config.json

`v30_v23_data_only_20261102/snapshot/config.json`（原授权工作区，未上传）

```json
{
  "route": "standard",
  "dataset_rows": 2418601,
  "world_size": 8,
  "global_batch_size": 256,
  "per_device_batch_size": 32,
  "num_epochs": 1,
  "max_pixels": 262144,
  "learning_rate": 3e-05,
  "lora_r": 32,
  "gradcache_mini_batch_size": 8
}
```



### 配置快照 v32_jev_mentor_v7_20261105/snapshot/config.json

`v32_jev_mentor_v7_20261105/snapshot/config.json`（原授权工作区，未上传）

```json
{
  "dataset_rows": 2418601,
  "world_size": 8,
  "num_epochs": 1,
  "max_pixels": 50176,
  "learning_rate": 3e-05,
  "lora_r": 32
}
```



### 配置快照 v33_v24_data_only_20261109/snapshot/config.json

`v33_v24_data_only_20261109/snapshot/config.json`（原授权工作区，未上传）

```json
{
  "route": "choices",
  "dataset_rows": 2418601,
  "world_size": 8,
  "global_batch_size": 256,
  "per_device_batch_size": 32,
  "num_epochs": 1,
  "max_pixels": 262144,
  "learning_rate": 3e-05,
  "lora_r": 32,
  "gradcache_mini_batch_size": 8
}
```



### 配置快照 wemm_official_direct_20261111/experiment.json

`wemm_official_direct_20261111/experiment.json`（原授权工作区，未上传）

```json
{
  "max_pixels": 1638400
}
```




## 关键故障与反例档案

### 1. 相同架构误认为相同初始化

现象是导师v6/v12比本地版本高，最初被怀疑为核心训练错误。排查将main加载路径、adapter_config、模型文件hash、tokenizer末token与loss源文件逐项对照。V09与导师v12的data/loss/wemm字节一致，CPU GradCache相对整batch梯度误差约3.81e-6；V30与导师v6 loss及GradCache亦相同，CPU两rank梯度误差约2.98e-7。但导师从已训练官方WeMM开始，本地从原始Qwen后训练权重经接口封装开始，读取位置也不同。解决方案是显式记录完整权重身份及初始化链，并新增统一起点实验，而不是把低分一律归为实现错误。上述测试属于小模型/CPU范围，不是完整真实八卡反向证明（E12/E13）。

### 2. 同一官方权重的67.59与69.07

E14核对完整权重SHA相同且九项题数、宏平均一致，导师67.586171、本地69.072761，差1.486590个百分点。查询指令、Options标题、BF16/FP32点积、每卡64/16及解析器不同。根因是协议组合不一致，而不是已发现权重损坏。不能把这1.49点描述为训练带来的改进。后续应冻结protocol_id，记录完整prompt、dtype、readout和parser版本，逐因素对照。

### 3. v6的68.55与V30的66.09无法直接归因

E13记载导师68.554821、V30 66.091763，但查询instruction并不一致；同时起点、像素预算94864/262144、GradCache16/8等不同。差2.463059个百分点不是“240w显式负样本训练失败”的单因素结论。现有文件支持接入负例确实进入loss，尚不能用此审计给每个训练因素分配贡献。

### 4. 联合读出和独立答案编码被混称为拼选项

WeMM拼候选改变query一侧，答案独立；JEV候选本来在联合prompt里，各option_end和decide直接参与计算。额外拼一遍可能改变分布、重复候选或读出语义。修正是在route_components及评测engine层绑定训练路线，用显式方法名而非目录简称选择适配器。V27又是原生LM-head字母目标，不能强塞embedding相似度评测器（E16及对应实现）。

### 5. RGB/RGBA/palette混合导致分布式超时

JEV-QEV数据训练曾在真实图像批次触发processor维度错误，其他rank继而allgather超时，掩盖首发异常。修复在ExactOptionsCollator._tokenize里先EXIF转正再转RGB；rgb_recovery.json保留失败、恢复与对照证据。重新从完整optimizer/RNG断点继续，而不是丢弃坏样本或改batch。后续四组JEV十项完成不能反推之前失败不存在，两个过程都需保留。

### 6. 平台父进程退出引发资源任务终止

历史V21/V22文档记录预检阶段误终止gpu_startup_guard父进程，导致节点任务退出且SSH不可达。修正以进程树和GPU上下文归属验证为前提，只SIGSTOP/SIGCONT已确认的GPU子worker，保留父进程；同时用文件锁避免多个实验争卡。这里不能把显存存在或GPU100%利用率直接认定为训练有效推进，需要step心跳与进程身份。

### 7. 字母/答案大小写与解析器差异

旧目录中有专门yes/no与parser-fixed评测入口。规范化标签本身是一个评测变量，须区分修正答案语义映射与改变模型输入字符串。不能把只修改yes/no大小写的某个协议结果混到另一套模板的表里。多份本地README有流程说明但无最终完整结果，报告保留为代码/流程存在，待补预测与最终summary。

### 8. 不完整快照被误认为整个campaign最终状态

V23/V25 final快照30/30；V24两query快照仅6/30；V27字母快照1/15；V23拼选项快照1/15；较早整合表275/322。即使远端后来完成，本地这份文件仍只能证明记录到的单元格。复盘不主动运行评测补空，也不把空值当零。最新分辨率run同理：启动成功、显存通过和最终效果属于不同证据。

### 9. 新发现的字符截断边界

`jev_qevdata_20261111/data_adapter.py:ExactOptionsCollator.__call__` 对question和option使用 `[:8000]` 字符切片。它与后续8192 token上限检查不是同一件事。此前某些README强调不静默截断，不能据此覆盖该具体实现。本次未统计真实数据中超过8000字符的条数，因此影响样本数和指标变化缺失；应补充触发计数和规范化输入审计，再决定是否修正。不要在复盘阶段修改原代码或把潜在问题写成已证实导致分差的根因。

## 统计可靠性与缺失值

绝对差与相对提升只在同一指标、相同样本/候选/推理协议下计算；不同训练路线的相同测试差值可作方案组合对比，但并非仅算法目标的消融。未执行多seed或配对显著性检验，当前不能报统计显著。未检出成本/延迟统一对照，不写提速百分比。所有其他提取指标保留原JSON路径于metric_index.json，存在重复不能直接平均。

## 集中待人工补充材料

1. 正式需求/立项材料、实习职责分配、导师及协作者审核记录、可归属的commit/PR。当前无Git历史，不具备独立作者认定基础。
2. 本地不完整实验的最终远端结果、逐题预测和完成标记；特别是yes/no统一重评、V22历史九项、V24两query、V27字母、V28/V29/V30/V32/V33的最新状态。
3. 最新V22分辨率消融的最终779步checkpoint、holdout及十项比较文件；当前只到启动审计。不能基于时间过去了多久猜测是否完成。
4. 各版本完整环境freeze、镜像digest、硬件与实际GPU小时/成本；只有若干历史环境快照，缺少统一吞吐延迟基线。
5. 训练和评测重叠/近重复审计、多seed及统计显著性、最终九项/七项不退化验证、完整十一项与private榜单结果。
6. 权重与大数据存储的保留期、访问负责人、许可证和离职后访问权限；当前报告不授权复制资产到个人设备或外部平台。

## 证据索引

| 证据ID | 路径 | 本次使用方式 |
| --- | --- | --- |
| E01 | `qev_warm_initializations_20261112/results_final.json`（原授权工作区，未上传） | 结构化复算/历史审计；README按C级 |
| E02 | `jev_qev_initializations_20261111/combined_results_final.json`（原授权工作区，未上传） | 结构化复算/历史审计；README按C级 |
| E03 | `qev_original_eval_20261110/comparison.json`（原授权工作区，未上传） | 结构化复算/历史审计；README按C级 |
| E04 | `qev_author_recipe_20261110/final_comparison.json`（原授权工作区，未上传） | 结构化复算/历史审计；README按C级 |
| E05 | `qev_mentor_reproduction_20261110/README.txt`（原授权工作区，未上传） | 结构化复算/历史审计；README按C级 |
| E06 | `qev_author_recipe_20261110/audit/experiment.json`（原授权工作区，未上传） | 结构化复算/历史审计；README按C级 |
| E07 | `qev_v22_resolution_20261112/audit/launch_acceptance.json`（原授权工作区，未上传） | 结构化复算/历史审计；README按C级 |
| E08 | `qev_v22_resolution_20261112/audit/baseline_differences.json`（原授权工作区，未上传） | 结构化复算/历史审计；README按C级 |
| E09 | `qev_v22_resolution_20261112/audit/resolution_cpu_check.json`（原授权工作区，未上传） | 结构化复算/历史审计；README按C级 |
| E10 | `qev_warm_initializations_20261112/mind2web_analysis.json`（原授权工作区，未上传） | 结构化复算/历史审计；README按C级 |
| E11 | `qev_mind2web_analysis_20261110/analysis.txt`（原授权工作区，未上传） | 结构化复算/历史审计；README按C级 |
| E12 | `outputs/code_comparison_v12_20261030/evidence.json`（原授权工作区，未上传） | 结构化复算/历史审计；README按C级 |
| E13 | `audit_v30_vs_mentor_v6_20261104/findings.json`（原授权工作区，未上传） | 结构化复算/历史审计；README按C级 |
| E14 | `audit_wemm_mentor9_20261103/findings.json`（原授权工作区，未上传） | 结构化复算/历史审计；README按C级 |
| E15 | [explicit_neg_training_20261029/data/README.md](README.md) | 结构化复算/历史审计；README按C级 |
| E16 | `explicit_pair_variants_20261101/README.txt`（原授权工作区，未上传） | 结构化复算/历史审计；README按C级 |
| E17 | `v21_v22_wemm_query_choices_20261027/README.txt`（原授权工作区，未上传） | 结构化复算/历史审计；README按C级 |
| E18 | `qwen35_base_independent_20261102/README.txt`（原授权工作区，未上传） | 结构化复算/历史审计；README按C级 |
| E19 | `v32_jev_mentor_v7_px512_20261105/README.txt`（原授权工作区，未上传） | 结构化复算/历史审计；README按C级 |
| E20 | `mcq_two_tables_20261029/snapshot/summary.json`（原授权工作区，未上传） | 结构化复算/历史审计；README按C级 |
| E21 | `eval_v23_v25_mcq_20261101/snapshot/final/summary.json`（原授权工作区，未上传） | 结构化复算/历史审计；README按C级 |
| E22 | `outputs/v24_two_query_eval_20261102/summary.json`（原授权工作区，未上传） | 结构化复算/历史审计；README按C级 |
| E23 | `outputs/v27_native_letters_eval_20261102/summary.json`（原授权工作区，未上传） | 结构化复算/历史审计；README按C级 |
| E24 | `eval_v23_allchoices_20261101/snapshot/summary.json`（原授权工作区，未上传） | 结构化复算/历史审计；README按C级 |
| E25 | `qev_v22_resolution_20261112/README.txt`（原授权工作区，未上传） | 结构化复算/历史审计；README按C级 |
| E26 | `qev_warm_initializations_20261112/launch_acceptance.json`（原授权工作区，未上传） | 结构化复算/历史审计；README按C级 |
| E27 | `jev_qev_initializations_20261111/rgb_recovery.json`（原授权工作区，未上传） | 结构化复算/历史审计；README按C级 |
