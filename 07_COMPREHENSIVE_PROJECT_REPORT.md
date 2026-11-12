# 完整项目技术复盘报告

## 阅读边界与证据分级

本报告仅面向授权团队内部，审计日期为 2026-11-12（Asia/Shanghai）。本次只读取当前本地 Workspace，并写入 `docs/project_review/`；未连接服务器、未启动训练或评测、未安装依赖、未下载数据、未使用外部服务。服务器路径是已有记录中的引用，不代表本次确认服务器仍存在或节点仍可用。未复制模型权重、训练样本或截图到报告目录。

证据分为：**A：本次静态核查或从现存结构化文件复算；B：带运行/校验/完成标记的历史审计及结果快照；C：README 等历史文档报告；D：代码存在，但无相应完成证据；H：待验证假设；M：缺失。** A 不等于重新运行了模型，B 也不等于当前远端状态。指标单位统一说明：accuracy 的 0–1 数值转为百分数，绝对差用百分点，相对提升用差值除以明确基线。

当前 Git `main` 没有任何提交，`git ls-files` 为空。目录命名日期、文件修改时间和文档内部时间可形成线索，不能替代提交历史或证明个人作者身份。源码和导师快照混存，文件所有权、当前目录用户名及脚本生成行为均不能自动推导为个人原创。

本地索引覆盖 106 个顶层资料目录、1,512 个文件；23 份配置快照、83 份 README、2,334 个顶层 Python 函数/类定义。提取的 973 条指标记录包含多个层级的重复汇总，**不是 973 个实验**。文件与 SHA256、JSON 路径、符号行号在 `evidence/`，大权重、依赖包正文和无关凭证不参与内容分析。

# 第一章 项目背景与研究目标

## 背景、目标与问题定义

工作区呈现的是多模态选择决策研究及其数据、训练和评测工程，而非已经上线的业务应用。没有可核验的产品需求单、客户验收或线上收益记录，因此不能把算法分数写成业务收入或生产服务改进。可还原的任务是：将图像与问题映射到可比较的表示，在候选答案中做选择；比较独立 embedding、联合 JEV 和原生 QEV 决策方式，并解释导师实现、官方模型与本地实验之间的差距。

早期需求集中在大规模混合问答训练能否增强选择能力、拼接选项是否有效、困难负例是否改善区分能力。后续暴露出更基础的问题：同属 Qwen3.5-2B 架构不代表同一训练起点；同一个“拼选项”名称可能对应不同向量读取位置；同一个评测集可能被转成自建四选一；相同权重也可能因提示、精度、解析与 batch 得到不同分数。因此项目逐渐从单纯堆训练版本，演进为训练路线对照、评测协议取证、可恢复实验工程及错题驱动的消融研究。

可操作的研究目标有三层。第一层是使数据转换、负例接入和多卡训练真正跑通；第二层是建立可以复核的同口径评测；第三层是在导师九项、用户七项不退化的约束下，提高 Decision Index 相关公开集合的表现。第三层涉及跨集合泛化和完整榜单私人部分，目前不能宣布整体达成。当前最完整的新结果是 QEV 十项子集，不能替代原九项、七项或完整榜单验证。

技术挑战包括：数百万样本与多种图片/文本格式对齐；不同 rank 文档数不等的对比学习；大模型小显存梯度重算；候选与图上字母保持一致；预训练权重、tokenizer 和向量读出语义绑定；节点替换与检查点完整性；最终从多个历史汇总中找出真正可比较的实验。

设计理由的证据边界：没有正式立项或会议决策记录。报告根据代码约束解释技术设计适配性；未经文档明确支持的当时动机，均不作为已确认的个人决策历史。早期v01～v08主要可见构建/启动/恢复辅助文件，不能仅凭脚本存在认定所有版本已完成。

| 工作包 | 主要目录/入口 | 功能 | 完成与证据 |
| --- | --- | --- | --- |
| P1 数据构建与管理 | vqav2_change_format/; convert_finevision_to_train.py; explicit_neg_training_20261029/data/; benchmark_downloads_20261028/ | 转换、精确负例关联、Arrow、图片/清单校验 | 格式代码A；440w关联统计B/C；远端全量文件未复核 |
| P2 WeMM独立编码研究 | v09_wemm_pretrain_v139/; v10_v08_px512/; v21_v22_wemm_query_choices_20261027/; explicit_neg_training_20261029/ | 标准query、query拼选项、跨卡文档池、GradCache | 核心实现A；历史版本完成情况不一 |
| P3 JEV与输出形式研究 | v11_vit_lora/; explicit_pair_variants_20261101/; v32_jev_mentor_v7_px512_20261105/; jev_qevdata_20261111/ | 联合候选读出、答案侧拼问题、字母监督、Base对照 | JEV-QEV数据四组有完整B；其他按快照 |
| P4 评测与协议审计 | qa10_*/; mcq_*/; eval_*/; audit_*/; outputs/code_comparison_v12_20261030/ | 集合适配、九项/七项表、解析/大小写/模板与权重审计 | 部分完整、部分仅代码/部分结果 |
| P5 QEV复现及初始化对比 | qev_environment_20261109/; qev_mentor_reproduction_20261110/; qev_author_recipe_20261110/; qev_warm_initializations_20261112/ | 原始Qwen/WeMM/V22/V24的QEV/JEV对照与原版比较 | 14个十项结果条件可追溯，详见03 |
| P6 实验运行与诊断 | recovery_20261021/; launch_guarded_training.py; run_training_guard.py; qev_mind2web_analysis_20261110/; qev_v22_resolution_20261112/ | 节点、锁、恢复、RGB故障、Mind2Web诊断、分辨率消融 | 历史恢复与检查B；最新消融仅启动证据，无最终成绩 |

| 时间线索 | 研发阶段 | 结论边界 |
| --- | --- | --- |
| 2026-10-16～20 | V10像素、V11视觉LoRA及V12/V13学习率、V14视觉LoRA | README含启动时间；配置快照为各自来源，不推定全部完成 |
| 2026-10-21～23 | 早期恢复、v09～v20及QA评测 | 以目录日期和config为线索；不是Git提交时间 |
| 2026-10-26～27 | 多种query协议与导师代码对齐、V21/V22 | 独立答案编码保持不变，query侧候选拼接；16卡/8卡 |
| 2026-10-28～29 | benchmark统一管理与显式负例混合 | 约440w保留行序、2372972行有可用负例 |
| 2026-10-30 | V09与导师v12审计 | 核心data/loss/wemm相同，但初始化和评测条件不同 |
| 2026-11-01～02 | V23～V30分支 | 标准/拼选项/JEV、答案侧拼问题、字母SFT、Base对照 |
| 2026-11-03～06 | 官方WeMM与导师条件审计、V32及yes/no | 确认模板/向量位置/精度/大小写的协议差异 |
| 2026-11-09～10 | QEV数据环境与原版复现 | 原始Qwen 72.76；官方QEV 74.32；继承QEV继续训练74.40 |
| 2026-11-11～12 | 四初始化JEV、三初始化QEV及直接embedding | 形成十项14条件矩阵 |
| 2026-11-12 | 最新V22分辨率消融 | 本地证据到10/779步；最终结果M，不能判断提升 |


# 第二章 总体技术架构

```mermaid
flowchart TD
 A[原始多模态问答 / 显式负样本 / QEV公开数据] --> B[格式转换 / 精确关联 / 过滤 / 数据清单哈希]
 B --> C[JSONL / Arrow / 图片路径]
 C --> D[冻结初始化与processor/tokenizer/chat模板]
 D --> W[WeMM 独立查询-答案编码]
 D --> J[JEV 联合序列候选与decide读出]
 D --> Q[QEV 工作区与决策读出头]
 D --> L[候选字母 next-token监督]
 W --> T[LoRA + BF16 + 梯度检查点]
 J --> T
 Q --> T
 L --> T
 T --> G[GradCache 或真实DDP小批量]
 G --> K[完整状态检查点 / 校验 / 恢复]
 K --> I[按训练路线匹配推理适配器]
 I --> S1[导师九项 / 用户七项 / 其他QA集合]
 I --> S2[QEV十项10480题]
 S1 --> Z[逐题结果 / 汇总 / 协议审计]
 S2 --> Z
 Z --> X[配对错题分析 / 单变量实验]
```

| 工作包 | 主要目录/入口 | 功能 | 完成与证据 |
| --- | --- | --- | --- |
| P1 数据构建与管理 | vqav2_change_format/; convert_finevision_to_train.py; explicit_neg_training_20261029/data/; benchmark_downloads_20261028/ | 转换、精确负例关联、Arrow、图片/清单校验 | 格式代码A；440w关联统计B/C；远端全量文件未复核 |
| P2 WeMM独立编码研究 | v09_wemm_pretrain_v139/; v10_v08_px512/; v21_v22_wemm_query_choices_20261027/; explicit_neg_training_20261029/ | 标准query、query拼选项、跨卡文档池、GradCache | 核心实现A；历史版本完成情况不一 |
| P3 JEV与输出形式研究 | v11_vit_lora/; explicit_pair_variants_20261101/; v32_jev_mentor_v7_px512_20261105/; jev_qevdata_20261111/ | 联合候选读出、答案侧拼问题、字母监督、Base对照 | JEV-QEV数据四组有完整B；其他按快照 |
| P4 评测与协议审计 | qa10_*/; mcq_*/; eval_*/; audit_*/; outputs/code_comparison_v12_20261030/ | 集合适配、九项/七项表、解析/大小写/模板与权重审计 | 部分完整、部分仅代码/部分结果 |
| P5 QEV复现及初始化对比 | qev_environment_20261109/; qev_mentor_reproduction_20261110/; qev_author_recipe_20261110/; qev_warm_initializations_20261112/ | 原始Qwen/WeMM/V22/V24的QEV/JEV对照与原版比较 | 14个十项结果条件可追溯，详见03 |
| P6 实验运行与诊断 | recovery_20261021/; launch_guarded_training.py; run_training_guard.py; qev_mind2web_analysis_20261110/; qev_v22_resolution_20261112/ | 节点、锁、恢复、RGB故障、Mind2Web诊断、分辨率消融 | 历史恢复与检查B；最新消融仅启动证据，无最终成绩 |


系统没有独立生产部署边界，核心交付是数据—训练—推理—评测—审计闭环。运行工程与算法实现必须共同交付，远端权重和图片不在本地仓库内，恢复前应核对依赖而不是单独运行某个Python文件。

# 第三章 数据构建与处理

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


# 第四章 核心算法与工程实现

## 四条计算路线与实现原理

### 独立embedding：WeMM接口不等于官方WeMM权重

定义共享编码器f，query为图像I、问题q及可选候选列表C的模板序列，文档为答案a。计算归一化表示 u=f(I,q[,C])/||f||，v=f(a)/||f||，选择 `argmax_j uᵀv_j`。训练损失为：

$$L=-\frac1B\sum_i\log\frac{\exp(su_i^Tv_{p(i)})}{\sum_{j\notin M_i}\exp(su_i^Tv_j)},\quad s=20.$$

`explicit_neg_training_20261029/train/independent_loss.py:MultipleNegativesRankingLoss.forward` 实现跨卡文档gather、正例offset与same-answer mask。每rank正例在前，然后展开全部负例；文档数不同，offset必须用前面rank的文档总数，而非简单rank乘query batch。`gather_batch_sizes` 收集长度、补齐gather后再去padding；`same_answer_negative_mask` 规范化答案并保留指定正例，降低显然的假负例。这是保守去重，不是语义等价判断。

```python
queries = encode(image_question_template)
documents = encode(positives_then_all_valid_negatives)
lengths = gather_document_counts()
positive_index = sum(lengths[:rank]) + arange(local_query_count)
all_documents = differentiable_gather(documents)
scores = normalize(queries) @ normalize(all_documents).T * 20
scores[same_answer_except_designated_positive] = minimum_value
loss = cross_entropy(scores, positive_index)
```

V09/V23为常规query，V21/V22/V24在query后列出全部候选，但答案仍逐个独立编码；V26将问题拼到答案侧，形成 f(q+a)，不能误标为query拼候选。不同模板会改变最后有效token所聚合的信息。历史审计确认官方WeMM读出token248077 `<embedding>`，原始Qwen经接口封装的部分版本读出198换行：同一pooling函数执行在不同语义位置，测试时临时添加token不等于训练对齐。

LoRA使用 `W'=W+(alpha/r)BA`，冻结大部分基础参数，仅训练低秩增量。v21/v22等配置r32/alpha32/dropout0，学习率3e-5；QEV后续r8/alpha16是另一套实验。BF16是前向数值格式，FP32归一化/点积策略属于评测口径，不应混称“都用了BF16所以完全相同”。

### GradCache：节省激活，不直接减少有效batch

`independent_wemm.py:WeMMGradCache` 分三阶段：无梯度分chunk编码并记录随机状态；将所有embedding作为叶张量计算完整对比损失，得到对embedding的梯度；恢复对应随机状态重算chunk，将上游梯度反传到模型。链式法则为 `dL/dtheta = sum_i (dL/de_i)(de_i/dtheta)`。缓存不是保存长期离线embedding，也不是普通梯度累积。

`create_minibatch` 用每样本图片数切 image_grid_thw，再按grid.prod累计切pixel_values，避免把图像patch按文本行直接切错。`RandContext` 保存CPU/CUDA RNG，保证dropout等随机行为重放一致。文档负例数不同会使各rank重放chunk数不同，因此 `_replay` 内no_sync，结束后按相同参数顺序统一all_reduce；`_sync_gradients` 为本rank未用但其他rank使用的参数补零，再平均。否则collective顺序不同可能挂起，或梯度缩放不正确。

缓存mini batch从16改8意味着更多次前向重算，不表示全局batch从256变128。总计算可能更慢，显存可能更省。已有CPU小模型比较支持实现一致性，但不能把它泛化为所有真实多模态八卡路径都已证明正确。

### JEV：候选向量是联合上下文中的读出

`jev_data.py:TrainCollator` 使用state、question、option-start、option-end与decide控制token，联合编码图像、问题和所有候选；每个候选从其结束token读取h_j，决策从最后decide读取h_d。它们共享一次上下文计算，候选向量并非单独对答案文本调用编码器得到。

`jev_loss.py:SupervisedContrastiveLoss.forward` 将跨rank候选flatten，decide作为anchor，按candidate_id/anchor_id识别正例。多个合法正例可以通过positive mask平均log概率；padding候选与同问题、同图片、同正例上下文的重复项被屏蔽。输入需要转义用户文本中的控制token，并检查标记出现次数及顺序，防止正文被误当readout位置。

在QEV数据上，`ExactOptionsCollator` 保留真实选项；mind2web、mind2web_k和options_in_image固定顺序，避免截图框字母与文字选项解绑。RGB修复在 `_tokenize` 中按EXIF转正并统一RGB，再交给batched processor。JEV与WeMM的“加选项”不能合并解释：前者候选本来就在原生prompt中。

### 字母SFT：与embedding排序不同的目标

V27在图像、问题和候选列表后，监督正确大写字母的第一个token，训练为完整词表的next-token交叉熵；推理时只在本题合法候选字母的logit间选择。2～10个候选对应A～J，不强制四选一。没有对生成解释做监督，也没有把完整答案embedding的相似度作为目标。`explicit_pair_variants_20261101/README.txt` 对上述范围写得明确；后续不能直接接独立embedding评测器去判断该模型能力。

### QEV：工作区、条件读出与决策头

`qev_warm_initializations_20261112/reference/train/common.py:create_model` 加载QwenEncoder，建立OptionModel、rank8 LoRA、readout/condition_readout/binding_head，冻结vision和base。作者依赖的本地实现不完全位于此workspace，不能将通用理论冒充已逐行审阅的完整binding模块。

本地 `batch_training.batch_loss` 可直接核实：以原生option_prompt构造问题与候选；system说明按决策标准选选项；追加4槽workspace与 `VeyraResult:` 标记；记录最后有效token，以及结果标记前一个条件位置。分别读取得分状态和条件状态，经model._readout与example_loss计算监督损失。数学上可概括为 `z=Readout(h_last, Condition(h_before_result), candidates)`，交叉熵/平滑及辅助结构以原生example_loss为准，不假设未经审阅的内部完整公式。readout不是free-form文本生成，也不是独立答案embedding检索。

collate_inputs为文本按左右padding补齐，拼接像素与grid，保持图片出现顺序。一次真实local batch前向后，按每组offset恢复读取位置。条件marker匹配使用最后追加的匹配位置，降低用户正文冒充内部位置的风险。总token超8192报错，不通过默默截断掩盖问题。

QEV DDP中rank取 `indices[rank::world]`。最后只有17个真实样本时，不足rank可用dummy构图，但损失乘0；每rank反传本地loss之和乘 `world/global_real_count`，DDP平均后恰等于真实样本均值。这样既不丢尾样本，也不重复计算其梯度。它与440w训练丢弃37个末尾样本的历史规则不同。

### 运行、检查点和证据链

embedding检查点在incomplete目录写LoRA、optimizer、scheduler、processor、每rank RNG，核对参数顺序、数据manifest、world size与run_fingerprint后发布COMPLETE并rename；恢复只允许本run目录。QEV以带UUID的不可变目录保存head、trainer_state及校验metadata，再更新latest.json，完整记录epoch/next_index/step与八rank RNG。两种格式不能互换恢复。

pipeline在GPU资源锁下确认上下文归属，只暂停已验证的guard GPU子进程，不结束平台父进程；训练、holdout、正式评测分阶段更新status，异常保留日志并只清理自身进程组。原始异常应在destroy_process_group前打印并让launcher终止同组worker，以免collective超时遮住真正报错。恢复应遵循同数据、同world和同初始化，不能因为节点换IP就改变实验定义。

### 数据精确关联

代码：`explicit_neg_training_20261029/data/prepare_data.py`（原授权工作区，未上传）。入口：`emit`（L24）、`canonical`（L28）、`query_value`（L32）、`join_key`（L37）、`normalize_answer`（L41）、`clean_negatives`（L47）、`clean_literal_escapes`（L70）、`arrow_row`（L74）、`arrow_rows`（L86）、`atomic_json`（L92）、`sha256_file`（L99）、`audit`（L107）、`materialize`（L201）、`build_arrow`（L253）、`main`（L278）。

按规范JSON key关联、过滤负例、生成Arrow与完成清单；原始字段有序hash是数据不改变的主要约束。

输入输出应与相邻模块共同验证：配置和字段存在只证明实现契约，实际执行范围应关联实验结果或预检记录。该模块的源文件SHA256可在文件索引中查到；跨版本同名类不保证字节相同。

### 查询拼接

代码：`v21_v22_wemm_query_choices_20261027/option_data.py`（原授权工作区，未上传）。入口：`question_with_options`（L14）、`sample_options`（L21）、`EpochSampler`（L37）、`TrainCollator`（L52）。

sample_options与question_with_options共享候选采样和拼接；local batch改变也改变可选负例池，因此16卡与8卡不一定是纯资源消融。



### 独立双塔输入

代码：`explicit_neg_training_20261029/train/independent_data.py`（原授权工作区，未上传）。入口：`TrainCollator`（L11）。

TrainCollator将query与document分别送processor，正例先放、负例后展平。需要与loss的positive offset约定一致。



### 跨卡InfoNCE

代码：`explicit_neg_training_20261029/train/independent_loss.py`（原授权工作区，未上传）。入口：`normalize_answer`（L15）、`gather_batch_sizes`（L21）、`gather_embeddings`（L30）、`gather_answer_labels`（L48）、`same_answer_negative_mask`（L57）、`MultipleNegativesRankingLoss`（L84）。

normalize_answer、gather_batch_sizes、gather_embeddings、same_answer_negative_mask与MultipleNegativesRankingLoss共同定义正负例及梯度边界。



### 梯度缓存

代码：`explicit_neg_training_20261029/train/independent_wemm.py`（原授权工作区，未上传）。入口：`RandContext`（L9）、`get_batch_size`（L24）、`create_minibatch`（L28）、`WeMMEmbeddingModel`（L58）、`WeMMGradCache`（L72）。

RandContext、create_minibatch、WeMMGradCache将缓存梯度重算到模型，图片patch切片与最终统一梯度归约是关键。



### 联合序列与readout

代码：`explicit_neg_training_20261029/train/jev_data.py`（原授权工作区，未上传）。入口：`escape_control_tokens`（L20）、`TrainCollator`（L24）。

TrainCollator验证每个控制token的个数、前后顺序，padding readout不代表有效候选。



### 联合对比损失

代码：`explicit_neg_training_20261029/train/jev_loss.py`（原授权工作区，未上传）。入口：`normalize_text`（L15）、`gather_embeddings`（L21）、`gather_metadata`（L27）、`same_context_negative_mask`（L35）、`SupervisedContrastiveLoss`（L55）。

SupervisedContrastiveLoss按anchor/candidate ID配正例；padding与同上下文重复答案屏蔽必须保留。



### 恢复一致性

代码：`explicit_neg_training_20261029/train/checkpointing.py`（原授权工作区，未上传）。入口：`sha`（L17）、`verify_sources`（L25）、`parameter_order`（L31）、`latest`（L35）、`save`（L41）、`restore`（L103）。

save/restore核对参数顺序、world、data hash、optimizer各参数step及初始化；COMPLETE最后发布。



### 多路线训练入口

代码：`explicit_neg_training_20261029/train/main.py`（原授权工作区，未上传）。入口：`atomic`（L31）、`heartbeat`（L38）、`verify_file_map`（L44）、`verified_paths`（L57）、`route_components`（L95）、`compute_loss`（L109）、`diagnostic_loss`（L117）、`verify_checkpoint_restore`（L139）、`run`（L171）。

route_components、compute_loss与run按route选择collator/loss/cache；不能仅替换评测器来改变训练目标。



### QEV数据转JEV

代码：`jev_qevdata_20261111/data_adapter.py`（原授权工作区，未上传）。入口：`ExactOptionsCollator`（L11）、`predict`（L59）。

ExactOptionsCollator保留真实候选，固定图上标号相关来源顺序，统一RGB；predict读取候选和decide并比较。



### JEV小数据训练

代码：`jev_qevdata_20261111/train.py`（原授权工作区，未上传）。入口：`capture`（L18）、`restore`（L21）、`checkpoint`（L24）、`run`（L39）。

capture/restore/checkpoint/run提供相同数据下独立实现的JEV训练；对应四初始化完整结果见E02。



### QEV构建与加载

代码：`qev_warm_initializations_20261112/reference/train/common.py`（原授权工作区，未上传）。入口：`bootstrap`（L13）、`build_lock`（L24）、`read_jsonl`（L33）、`atomic_text`（L38）、`write_json`（L54）、`write_jsonl`（L59）、`digest`（L66）、`manifest`（L70）、`create_model`（L75）、`load_checkpoint`（L103）。

create_model构造OptionModel及新LoRA/heads，load_checkpoint核对base config、权重校验和与trainable键集合。此文件是基线参考；warm准备脚本额外加入初始化身份验证。



### QEV真实批前向

代码：`qev_warm_initializations_20261112/reference/train/batch_training.py`（原授权工作区，未上传）。入口：`collate_inputs`（L6）、`batch_loss`（L37）。

collate_inputs和batch_loss保持图片顺序、padding offset、last/condition位置与每样本loss；每次local batch只做一次backbone forward。



### 尾batch与缩放

代码：`qev_warm_initializations_20261112/reference/train/distributed_utils.py`（原授权工作区，未上传）。入口：`global_batches`（L5）、`backward_global_batch`（L15）、`merge_holdout`（L36）。

global_batches、backward_global_batch、merge_holdout分别负责数据游标、全局均值与按样本数合并holdout。



### QEV训练与状态

代码：`qev_warm_initializations_20261112/reference/train/train_distributed.py`（原授权工作区，未上传）。入口：`capture_rng`（L23）、`restore_rng`（L28）、`save_checkpoint`（L35）、`GoldLoss`（L66）、`validate_data`（L77）、`run`（L88）、`main`（L220）。

save_checkpoint、run、main覆盖DDP、seed、warmup/cosine、最终holdout与完成发布；保存trainable delta必须配相同base链。



### 原生推理

代码：`qev_warm_initializations_20261112/reference/test/local_engine.py`（原授权工作区，未上传）。入口：`LocalQEVEngine`（L26）。

LocalQEVEngine通过本地load_checkpoint加载正确初始化与heads，再沿用作者QEVEngine；eval预算独立设为1638400。



### 正式评测协调

代码：`qev_warm_initializations_20261112/reference/test/run_eval.py`（原授权工作区，未上传）。入口：`main`（L15）。

八worker round-robin分片、独立可见GPU、合并唯一run_id、无error后官方score；selected_suite_complete用于所选十项完整性。



### 初始化对照隔离

代码：`qev_warm_initializations_20261112/prepare.py`（原授权工作区，未上传）。入口：`sha`（L23）、`save`（L31）、`main`（L60）。

复用数据及测试输入，V22/V24/WeMM独立目录，源模型probe与字母embedding验证，防止错误加载原始Qwen或旧JEV adapter。



### 分辨率单变量

代码：`qev_v22_resolution_20261112/resolution_policy.py`（原授权工作区，未上传）。入口：`training_pixels`（L11）、`observe`（L23）、`statistics`（L41）。

training_pixels使用独立按样本seed的随机生成器；observe只诊断实际image grid，不能用legacy train_pixels默认值判断真正训练预算。



### 新预算正确性

代码：`qev_v22_resolution_20261112/verify_resolution.py`（原授权工作区，未上传）。入口：`main`（L19）。

核对不消耗全局RNG、顺序无关、真实单图/双图的processor张量、loss及gradient位等价。实际通过报告在E09。



### 最终配对对比

代码：`qev_v22_resolution_20261112/compare_results.py`（原授权工作区，未上传）。入口：`read`（L10）、`main`（L14）。

比较相同payload/image hash的十项结果与973题Mind2Web切片；脚本存在不等于comparison.json已产出。



### 下载与验收

代码：`benchmark_downloads_20261028/download.py`（原授权工作区，未上传）。入口：`atomic`（L23）、`digest`（L30）、`verify`（L40）、`key`（L51）、`update`（L55）、`free_space`（L64）、`download`（L72）、`validate_dataset`（L128）、`main`（L171）。

download/verify/validate_dataset定义断点与校验入口；本次不运行，不推定全部benchmark现在下载完整。



### 监督恢复

代码：`v21_v22_wemm_query_choices_20261027/supervise.py`（原授权工作区，未上传）。入口：`write_json`（L15）、`read_json`（L22）、`process_tree`（L29）、`stop_process`（L53）、`ProgressWatch`（L89）、`supervise`（L116）。

ProgressWatch与supervise监测心跳、初始化超时与有限重试；停止/重启限定本实验，不结束平台parent。




# 第五章 实验设计与完整实验记录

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

## 结果解读：相同协议下能证明什么

QEV初始化三组中V22为73.139884%，V24为73.106520%，官方WeMM为72.684871%；原始Qwen硬标签QEV为72.761088%。V22对原始Qwen的绝对增益约0.379个百分点，相对约0.521%；V24约0.345个百分点，相对约0.475%。V22与V24仅差0.033个百分点，是单seed小差异，不能据此判断显式负例整体优劣。两者的早期embedding预训练是否含显式负例是初始化差异，不意味着后续JEV/QEV不使用候选干扰项。

官方原版QEV为74.318308%，V22仍落后1.178424个百分点；十项子集Index则为61.450560对63.539807，差2.089248。Index基于chance归一化、clipping及权重，并不是准确率的另一种写法。R-Bench-M在该记录中的权重0.5，因此它的大幅提高对Index和简单宏平均的影响不同。`complete:false`在这些十项文件中指完整十一项范围未满足；`selected_suite_complete:true`且缺失0表示所选十项确实完成，不能看到false就说训练或十项评测失败。

V22的Mind2Web为755/973，官方为844/973，净差89题；V24为699/973，净差145题。V22在官方独对的113题中有85题将gold排第二；V24相应为126/171。这支持优先排查竞争控件排序，但不能证明模型已正确读取全部文字。按原图目标宽度≤40像素分组，官方72.73%、V22 54.55%、V24 52.73%；有3～5步历史时为87.28%、75.80%、70.49%。分层有控件类型和任务难度混杂，不能把差值解释为历史长度或分辨率的因果效应。

V22的TYPE定位95.00%略高于官方94.17%，CLICK为75.03%对85.53%，SELECT为76.39%对87.50%。因此“整个网页理解能力全面弱”不够精确，主要净损失来自点击及候选细分。单项来源、样本规模、切片定义和配对统计在E10，未对973题做全量人工错误语义标注。

此前原始Qwen复现的额外分辨率推理显示：262144预算下原版35.66%、复现22.92%；655360下77.18%、64.03%；1638400下86.74%、74.61%。这属于改变测试预算、不训练的诊断，并不证明改变训练分辨率一定有效，更不能将旧复现组数字归给最新V22/V24。最新训练分辨率消融采用固定262144改为每样本从262144、1048576、1638400选一档；其他训练参数和评测代码保持一致。当前本地只有启动到10/779步的审计，最终分数缺失，必须等待完成记录。

74.396998%的公开配方继续训练组略高于官方74.318308%，绝对约0.078690个百分点，相对约0.1059%。它同时改变初始化继承、数据补充、教师、预算、batch和学习率，不构成某一个优化独立有效的证明。完整公开/私有榜单与“九项、七项均不降低”的联合目标仍缺证据。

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

# 第六章 关键技术问题及解决过程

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


# 第七章 最终效果与成果分析

最完整的成果是数据、训练、推理与评测审计闭环，以及14个QEV十项条件。V22→QEV为73.139884%，官方QEV为74.318308%。公开配方继续训练达到74.396998%，但继承已有QEV能力，不能视为从原始Qwen独立复现。V23/V25历史15项final快照完整，其他campaign按已有单元格保留。最新分辨率实验尚无本地最终结果。逐项指标和配对分析已在第五章完整列出；本章按交付验收维度评价。

### 完成状态分层

已验证的静态事实包括核心训练目标与配置、数据与模型身份审计及现存结果复算。历史运行B级包括QEV主线完成、完整15项V23/V25、分辨率预检。C级为未附完整运行证据的README报告。D级为只有代码的重评或某些分支。M级为最新消融最终分数、完整榜单/private、多seed及线上成本。上述层级不互相替代。

不能认定全部算法改进都有效：官方WeMM query加候选在该十项直接评测提升，而JEV/QEV路线的比较还包括不同目标与heads；V24含负例预训练没有稳定超过V22；Mind2Web错误仍集中在具体控件选择。正式部署和业务收益未验证。

# 第八章 个人工作与技术贡献

## 项目产出、个人归属及面试表达边界

能核实的首先是工程产物，而不是个人作者：存在精确关联负例构建器、三路线训练实现、检查点校验与恢复、多个版本的评测适配器、协议差异审计、QEV初始化对照、RGB恢复和Mind2Web配对诊断。这些产物都有源文件/配置/结果入口，不能仅因存放在当前用户名目录下就认定为个人原创。

当前Git没有提交，因此“独立实现”“主导整个算法”“原创QEV架构”等归属均缺乏可独立核验的证据。导师代码快照明确表明大量基础算法与训练框架具有继承关系；QEV核心OptionModel来自固定作者源码。可提出的个人工作候选是：实验需求与方案对比、数据构建与校验、训练编排和故障恢复、评测协议治理、结果对照及错误诊断。每一项应由导师确认职责、完成时间与协作边界，再转为个人成果。

贡献核实表应按“产物存在/运行证据/原创边界/归属材料”四列管理：源码存在证明做出了什么，完成标记证明执行到哪一步，作者来源说明复用什么，任务单与审核记录说明由谁完成。缺少任何一类都不能用其他三类替代。人工待补材料包括导师确认、任务记录、PR/commit补充、原始脚本来源和允许公开的成果范围。

### 五项有依据的技术亮点

1. 原始问题：不同数据量和负例注入方式混在一起。方案：在440w基表按精确query-positive key接入负例。关键实现：冲突阻断、有序原字段hash、Arrow逐分片验证。证据：E15统计与manifest。效果：保留4404773原样本，2372972行有可用显式负例；这是数据可追溯性收益，不是已证明所有评测上涨。
2. 原始问题：跨rank不同文档数与GradCache重放次数导致索引或collective错误。方案：长度gather、全局positive偏移、no_sync重算后统一梯度归约。关键实现：independent_loss/independent_wemm。证据：CPU分布式梯度对照与训练恢复记录。效果：提供可验证的多卡训练路径；无可靠吞吐/成本基线，不能报百分比提速。
3. 原始问题：模型低分难分辨训练与评测问题。方案：权重身份、模板、向量位置、点积精度和parser全链审计。证据：E12～E14。效果：定位到同权重评测可相差1.486590pp，避免把它误当训练收益。
4. 原始问题：架构对比被初始化与数据掩盖。方案：统一49809/1816数据和十项10480输入，对四种初始化比较JEV与QEV。证据：E01～E06。效果：形成14条可追溯条件，V22→QEV73.14%，JEV同起点69.30%；二者目标与参数不同，差值是路线组合比较，不能归于单个head设计。
5. 原始问题：只看均分不知下一步改什么。方案：973题配对、动作/历史/目标宽度分层和真实截图检查，再安排训练分辨率单变量。证据：E10/E11与E07～E09。效果：定位网页点击和小控件短板，建立可检验实验；新分辨率最终收益尚未证明。

### 经验与局限

应先冻结评测再训练，先明确base身份再讨论模型名称，先用单变量证伪再叠加多因素。恢复不是只加载LoRA；训练语义还依赖optimizer、scheduler、RNG与数据游标。实验名应含数据/初始化/route/协议/seed，减少v12等同名在不同作者目录中造成的混淆。

尚无多seed置信区间、配对显著性检验或统一成本统计；只有部分真实batch与CPU玩具模型一致性证据；负例的语义假负例未完全控制；旧QA自建候选存在简单干扰项带来的天花板偏差；数据重叠需要更系统的按图片、问题和来源审计。上述限制应进入交接与面试说明，不能在追求好看分数时省略。

### 版本试验的补充边界

v10说明仅将v08像素从224²改512²；v11在v10上加ViT attention LoRA；v12对v10改峰值LR1e-5；v13对v09独立编码改LR1e-5；v14对v09加ViT LoRA。v18是导师原2419546行加四类数据到3043646行的联合路线，不能误叫v17独立路线；v20尝试训练文本语义等价mask与固定16候选，代码存在不证明最终指标改善。这些历史分支的具体完成和收益必须回到对应实验文件，不从命名推测。


归属结论：本次核实工程产物与研究记录存在，尚不能以Git历史核实个人作者和独立实现范围。离职材料应由导师逐项确认后署名，避免将复用的WeMM/JEV/QEV核心算法写为个人原创。

# 第九章 项目不足与后续优化

## 集中待人工补充材料

1. 正式需求/立项材料、实习职责分配、导师及协作者审核记录、可归属的commit/PR。当前无Git历史，不具备独立作者认定基础。
2. 本地不完整实验的最终远端结果、逐题预测和完成标记；特别是yes/no统一重评、V22历史九项、V24两query、V27字母、V28/V29/V30/V32/V33的最新状态。
3. 最新V22分辨率消融的最终779步checkpoint、holdout及十项比较文件；当前只到启动审计。不能基于时间过去了多久猜测是否完成。
4. 各版本完整环境freeze、镜像digest、硬件与实际GPU小时/成本；只有若干历史环境快照，缺少统一吞吐延迟基线。
5. 训练和评测重叠/近重复审计、多seed及统计显著性、最终九项/七项不退化验证、完整十一项与private榜单结果。
6. 权重与大数据存储的保留期、访问负责人、许可证和离职后访问权限；当前报告不授权复制资产到个人设备或外部平台。


### 优化顺序与验收

第一，补回最新训练分辨率实验全链完成证据，固定同seed和同初始化，比较Mind2Web及其小控件/历史切片，同时检查其他九项是否下降。第二，做至少多个独立seed并用配对bootstrap或McNemar等适合二值配对结果的检验，报告方差与样本量，而非仅两个小数的均分。第三，检查按图片和问题的训练/测试近重复，识别显式负例中可能正确的答案。第四，补九项和用户七项的同协议泛化，最后才讨论完整榜单；MMMU-Pro视觉题与private部分不能省略却仍称完整榜单。第五，建立GPU小时、实际step时间、峰值显存、评测延迟和能耗/成本的统一日志，当前无可靠统一效率基线。

这些是建议验证方向，不是本次已完成的实验。本次没有新增训练或依赖安装。

# 第十章 项目复盘与技术经验



应先冻结评测再训练，先明确base身份再讨论模型名称，先用单变量证伪再叠加多因素。恢复不是只加载LoRA；训练语义还依赖optimizer、scheduler、RNG与数据游标。实验名应含数据/初始化/route/协议/seed，减少v12等同名在不同作者目录中造成的混淆。

尚无多seed置信区间、配对显著性检验或统一成本统计；只有部分真实batch与CPU玩具模型一致性证据；负例的语义假负例未完全控制；旧QA自建候选存在简单干扰项带来的天花板偏差；数据重叠需要更系统的按图片、问题和来源审计。上述限制应进入交接与面试说明，不能在追求好看分数时省略。

### 版本试验的补充边界

v10说明仅将v08像素从224²改512²；v11在v10上加ViT attention LoRA；v12对v10改峰值LR1e-5；v13对v09独立编码改LR1e-5；v14对v09加ViT LoRA。v18是导师原2419546行加四类数据到3043646行的联合路线，不能误叫v17独立路线；v20尝试训练文本语义等价mask与固定16候选，代码存在不证明最终指标改善。这些历史分支的具体完成和收益必须回到对应实验文件，不从命名推测。


## 交接对象、环境和状态

本目录是研究工作区的离线证据集合，不是可在macOS直接一键训练的完整部署仓库。训练数据、图片、权重及部分作者源码在历史 `/dc-hl/` 共享存储，虚拟环境和缓存位于节点 `/ephstorage/`；节点IP、临时盘与路径可失效。本次没有连接远端核验存活、余额或存储。最新分辨率实验本地审计记录节点172.22.245.8、8张A100 80GB、pipeline PID452255，但**这不是当前进程在线证明**。交接时须由接收人在获授权节点只读检查实际状态，再决定是否恢复。

QEV主要对照使用Python3.12.13、torch2.10.0+cu129、transformers5.17.0；原始Qwen→QEV72.76与官方QEV公开配方部分记录为torch2.10.0+cu128。二者CUDA构建差异已经记录，不能称所有跨日实验环境完全相同。QEV版本固定作者commit38841034a3455c2bcb44426fb84de56728dd77fe，运行依赖缺失时先申请和准备隔离环境，不在全局或正在运行的环境里升级。V32像素512版本文档明确没有验证容器镜像digest，镜像tag不能证明精确环境一致。

### 目录职责和权威输出

* embedding训练：原run/config.json与outputs/FINAL_COMPLETE.json、LoRA/merged权重、训练日志一起保存，不能只保留checkpoint名字。
* QEV训练：train/outputs/qev2b_mentor_8gpu_batch64/latest.json指向不可变checkpoint，checkpoint.json校验head.safetensors与base配置，trainer_state.pt含optimizer及rank RNG。推理必须重建相同初始化链。
* 正式评测：test/outputs/public_10_8card/{results.jsonl,subset-scores.json,merged_status.json}；逐题payload/image hash验证同口径，aggregate不替代逐题文件。
* 数据：train/dev JSONL、ready.json及图片根目录；对于440w负例数据还包括原JSONL、Arrow、manifest和有序原字段hash。
* 最新分辨率实验：`/dc-hl/<AUTHORIZED_USER>/projects/qev_reproduce/qev_from_v22_elastic_resolution_20261112_v01`。旧对照为同父目录下qev_from_v22_20261112_v01，不能从后者已经QEV训练779步的最终权重继续来代替新实验的原始V22起点。

### 命令清单：仅供接收人在授权环境复核

以下命令来自现有脚本和历史路径，**本次未执行，不保证当前节点路径仍有效**。本地先阅读状态、config、源文件hash和依赖清单；确认无同run进程、GPU锁与上下文归属后才允许执行训练入口。

```bash
# QEV项目目录内的只读查看
cat status.json
cat train/outputs/qev2b_mentor_8gpu_batch64/latest.json
tail -n 20 train/outputs/qev2b_mentor_8gpu_batch64/metrics.jsonl
cat test/outputs/public_10_8card/subset-scores.json
# 最新分辨率项目完成后查看
cat comparison.json
```

```bash
# 历史8卡环境；仅在已获训练授权且检查资源后使用
PY=/ephstorage/zihao_qev_warm_20261112_v01/env312/bin/python
# 在目标项目根目录运行整体pipeline：CPU检查、资源锁、GPU检查、训练、评测
"$PY" -u pipeline.py
# 仅列示实际底层训练入口；直接运行会绕过pipeline的资源与预检保护
# CUDA_VISIBLE_DEVICES=0,1,2,3,4,5,6,7 "$PY" -m torch.distributed.run \
#   --standalone --nproc_per_node=8 train_distributed.py
# 原生评测入口位于项目test目录，需已完成的本run checkpoint
# "$PY" -u run_eval.py
```

V21/V22历史embedding入口为operations.py start --node-rank 0，16卡实验还需要另一节点rank1，完整参数由config和allocation共同校验。不能沿用已失效IP直接重启，也不能把8卡checkpoint恢复到16卡。原入口支持的恢复行为以对应版本代码为准，不将QEV trainer_state格式用于embedding恢复。

### 最小复现流程及验收门槛

1. 接收人确认权限、实际文件存在性、磁盘容量、GPU类型、环境版本及无冲突进程；本次报告不代替资源授权。
2. 找到目标run而非同名导师目录，核对模型完整权重SHA、processor/tokenizer/chat_template、数据manifest、训练route与评测protocol。model.safetensors与adapter/head不是同一种产物。
3. 复核train/dev样本数和ID不交叉、图片完整性、SHA及输入序列契约。复现QEV主线须精确使用49809/1816和10480测试输入。
4. 在独立临时输出中执行版本自带CPU/8GPU预检，检查非零梯度、整batch对照与checkpoint roundtrip；预检权重不得进入正式初始化。
5. 从原初始化训练或从本run完整断点恢复；记录world、seed、batch/accumulation、末尾样本规则和图像面积预算。禁止OOM后静默降batch或删题。
6. 在holdout无错误并完成发布checkpoint后运行匹配engine；核查所有rank退出码、missing/error数、题数及selected_suite_complete，再出结果表。
7. 对照相同payload/image hashes做配对统计，分离绝对百分点与相对提升。完整榜单/private部分未跑就不声称超过榜单。

### 必须交接与补齐的事项

- 原始业务目标/验收指标和导师确认的个人职责，当前无提交历史，需任务单、评审或签字确认。
- 各远端最终checkpoint路径、模型/数据清单hash、作者源码、离线可安装依赖和存储负责人；不要复制凭证或将公司资产上传个人平台。
- 最新V22分辨率实验的最终checkpoint、完整训练/holdout记录、十项scores和comparison.json。本地仅10/779启动证据，不能定为完成或失败。
- V24两query、V27字母、yes/no重评等本地不完整快照的最终证据；未找到完整结果前保留M/D等级。
- 训练数据与评测数据按ID/图片/文本近重复的泄漏检查、多seed重复、配对显著性和统一延迟/吞吐/显存/成本记录，均未形成完整审计闭环。
- 训练平台guard父进程生命周期、节点替换流程、所有资源锁和停止方式，交接时现场确认；不要执行kill父进程的旧错误操作。
- 已知源码/配置/结果多目录同名、model加载链接依赖旧run，删除旧目录前先确认依赖图；本报告没有进行清理或移动。

部署方面没有生产服务、API SLA、线上灰度、回滚与业务监控验收证据。应交付为研究训练评测系统，不得写为已上线平台。通用Agent、RAG、RL/GRPO/reward链路没有实现证据，网页任务是离线候选决策，不是本项目在线操控浏览器的完成率。


# 附录A：主证据索引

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

# 附录B：完整目录映射

| 顶层目录 | 文件数 | 归类（不等于运行证明） |
| --- | --- | --- |
| aokvqa_wemm_queryonly_20261027 | 4 | P4 评测/审计 |
| audit_v30_vs_mentor_v6_20261104 | 14 | P4 评测/审计 |
| audit_wemm_mentor9_20261103 | 5 | P4 评测/审计 |
| benchmark | 8 | P1 数据 |
| benchmark_downloads_20261028 | 6 | P1 数据 |
| benchmark_mme_resume_20261029 | 7 | P1 数据 |
| diagnose_aokvqa_20261027 | 4 | P6 工程/待归类辅助 |
| epoch2_continuations | 21 | P2/P3 模型版本 |
| eval_historical_px512_20261022 | 10 | P4 评测/审计 |
| eval_mcq9_only_cutover_20261022 | 5 | P4 评测/审计 |
| eval_mcq9_px512_20261022 | 10 | P4 评测/审计 |
| eval_mentor_mcq9_px1843200_20261022 | 12 | P4 评测/审计 |
| eval_round_20261022 | 12 | P4 评测/审计 |
| eval_screenshot14_yesno_mentor9_20261106 | 2 | P4 评测/审计 |
| eval_v01_nativeqwen | 6 | P4 评测/审计 |
| eval_v02_highres | 2 | P4 评测/审计 |
| eval_v22_two_modes_20261110 | 2 | P4 评测/审计 |
| eval_v23_allchoices_20261101 | 29 | P4 评测/审计 |
| eval_v23_v25_mcq_20261101 | 33 | P4 评测/审计 |
| eval_v24_two_modes_20261102 | 24 | P4 评测/审计 |
| eval_v27_letter_native_20261102 | 20 | P4 评测/审计 |
| eval_v28_v30_mentorv6_20261105 | 9 | P4 评测/审计 |
| eval_v29_v32_mentor9_20261106 | 7 | P4 评测/审计 |
| eval_v30_mentorv6_yesno_20261105 | 7 | P4 评测/审计 |
| eval_v32_user_protocol_20261106 | 1 | P4 评测/审计 |
| eval_v32_user_yesno_20261106 | 2 | P4 评测/审计 |
| explicit_neg_training_20261029 | 35 | P2/P3 模型版本 |
| explicit_pair_variants_20261101 | 42 | P2/P3 模型版本 |
| jev_diagnostics_20261027 | 7 | P6 工程/待归类辅助 |
| jev_qev_initializations_20261111 | 13 | P5/P6 QEV与诊断 |
| jev_qevdata_20261111 | 14 | P5/P6 QEV与诊断 |
| length_filter_audit | 3 | P6 工程/待归类辅助 |
| mcq_all_known_v02_20261029 | 24 | P4 评测/审计 |
| mcq_two_tables_20261029 | 6 | P4 评测/审计 |
| mcq_union_all_completed_20261029 | 23 | P4 评测/审计 |
| native_mcq4_eval_20261028 | 19 | P4 评测/审计 |
| native_mcq_20261026 | 22 | P4 评测/审计 |
| outputs | 53 | P6 工程/待归类辅助 |
| public_wemm_qa10_20261022 | 15 | P4 评测/审计 |
| qa10_eval_20261022 | 11 | P4 评测/审计 |
| qa10_jev_joint_20261022 | 12 | P4 评测/审计 |
| qa10_mcq_compare_20261026 | 28 | P4 评测/审计 |
| qa10_mcq_v09e1_addendum_20261026 | 14 | P4 评测/审计 |
| qa10_mentor_joint_jev6_20261027 | 15 | P4 评测/审计 |
| qa10_percandidate_all7_20261026 | 16 | P4 评测/审计 |
| qa10_two_query_modes_all8_20261026 | 20 | P4 评测/审计 |
| qa10_v09_epochs_allchoices_20261027 | 16 | P4 评测/审计 |
| qa10_verified_native_20261023 | 12 | P4 评测/审计 |
| qev_author_recipe_20261110 | 25 | P5/P6 QEV与诊断 |
| qev_environment_20261109 | 10 | P5/P6 QEV与诊断 |
| qev_mentor_reproduction_20261110 | 5 | P5/P6 QEV与诊断 |
| qev_mind2web_analysis_20261110 | 22 | P5/P6 QEV与诊断 |
| qev_original_eval_20261110 | 19 | P5/P6 QEV与诊断 |
| qev_repro_data_20261106 | 7 | P5/P6 QEV与诊断 |
| qev_v22_resolution_20261112 | 13 | P5/P6 QEV与诊断 |
| qev_warm_initializations_20261112 | 40 | P5/P6 QEV与诊断 |
| qwen35_base_independent_20261102 | 42 | P2/P3 模型版本 |
| recover_v28_v29_v30_20261103 | 3 | P6 工程/待归类辅助 |
| recovery_20261021 | 11 | P6 工程/待归类辅助 |
| reports | 7 | P6 工程/待归类辅助 |
| research_qwen35_base_20261102 | 2 | P6 工程/待归类辅助 |
| test_20261028_addendum | 10 | P4 评测/审计 |
| test_aokvqa_pair_20261027 | 3 | P4 评测/审计 |
| transformers_candidates | 5 | P6 工程/待归类辅助 |
| v08_eval_8gpu | 6 | P2/P3 模型版本 |
| v08_eval_all | 4 | P2/P3 模型版本 |
| v08_eval_marker | 6 | P2/P3 模型版本 |
| v09_v10_eval_v01 | 11 | P2/P3 模型版本 |
| v09_v11_eval_v02 | 9 | P2/P3 模型版本 |
| v09_wemm_pretrain_v139 | 8 | P2/P3 模型版本 |
| v10_epoch2_eval_v03 | 9 | P2/P3 模型版本 |
| v10_v08_px512 | 10 | P2/P3 模型版本 |
| v11_vit_lora | 9 | P2/P3 模型版本 |
| v12_v10_lr1e5 | 28 | P2/P3 模型版本 |
| v13_v09_lr1e5 | 32 | P2/P3 模型版本 |
| v14_v09_vit_lora | 33 | P2/P3 模型版本 |
| v15_v10_lengthclean432w | 2 | P2/P3 模型版本 |
| v16_v09_lengthclean432w | 17 | P2/P3 模型版本 |
| v17_eval_mentor_highres_20261022 | 3 | P2/P3 模型版本 |
| v17_eval_v01 | 9 | P2/P3 模型版本 |
| v17_eval_v02 | 15 | P2/P3 模型版本 |
| v17_mentor_v139_exact | 17 | P2/P3 模型版本 |
| v18_v10_mentor_plus4 | 19 | P2/P3 模型版本 |
| v19_mcq9_allchoices_20261027 | 9 | P2/P3 模型版本 |
| v19_v17_px512 | 6 | P2/P3 模型版本 |
| v20_v11_semantic16 | 14 | P2/P3 模型版本 |
| v21_native_mcq7_eval_20261029 | 17 | P2/P3 模型版本 |
| v21_native_mcq7_questiononly_20261029 | 20 | P2/P3 模型版本 |
| v21_v22_wemm_query_choices_20261027 | 18 | P2/P3 模型版本 |
| v22_v24_embedding_direct_20261112 | 12 | P5/P6 QEV与诊断 |
| v30_mentor9_user7_20261104 | 7 | P2/P3 模型版本 |
| v30_mentor_v6_eval_only_20261104 | 7 | P2/P3 模型版本 |
| v30_v23_data_only_20261102 | 9 | P2/P3 模型版本 |
| v31_mentor_v6_repro_20261104 | 12 | P2/P3 模型版本 |
| v32_jev_mentor_v7_20261105 | 37 | P2/P3 模型版本 |
| v32_jev_mentor_v7_px512_20261105 | 9 | P2/P3 模型版本 |
| v32_native_resolution_probe_20261105 | 7 | P2/P3 模型版本 |
| v33_v24_data_only_20261109 | 7 | P2/P3 模型版本 |
| vqav2_change_format | 4 | P1 数据 |
| wemm_mcq_allchoices_20261026 | 16 | P4 评测/审计 |
| wemm_mcq_paired_20261026 | 14 | P4 评测/审计 |
| wemm_mentor9_exact_20261104 | 5 | P6 工程/待归类辅助 |
| wemm_official_direct_20261111 | 10 | P5/P6 QEV与诊断 |
| wemm_wheels | 3 | P6 工程/待归类辅助 |
| wemm_wheels_latest | 1 | P6 工程/待归类辅助 |
| wemm_wheels_py310 | 57 | P6 工程/待归类辅助 |

# 附录C：配置记录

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


