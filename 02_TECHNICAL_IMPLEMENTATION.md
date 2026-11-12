# 技术方案与核心实现

## 阅读边界与证据分级

本报告仅面向授权团队内部，审计日期为 2026-11-12（Asia/Shanghai）。本次只读取当前本地 Workspace，并写入 `docs/project_review/`；未连接服务器、未启动训练或评测、未安装依赖、未下载数据、未使用外部服务。服务器路径是已有记录中的引用，不代表本次确认服务器仍存在或节点仍可用。未复制模型权重、训练样本或截图到报告目录。

证据分为：**A：本次静态核查或从现存结构化文件复算；B：带运行/校验/完成标记的历史审计及结果快照；C：README 等历史文档报告；D：代码存在，但无相应完成证据；H：待验证假设；M：缺失。** A 不等于重新运行了模型，B 也不等于当前远端状态。指标单位统一说明：accuracy 的 0–1 数值转为百分数，绝对差用百分点，相对提升用差值除以明确基线。

当前 Git `main` 没有任何提交，`git ls-files` 为空。目录命名日期、文件修改时间和文档内部时间可形成线索，不能替代提交历史或证明个人作者身份。源码和导师快照混存，文件所有权、当前目录用户名及脚本生成行为均不能自动推导为个人原创。

本地索引覆盖 106 个顶层资料目录、1,512 个文件；23 份配置快照、83 份 README、2,334 个顶层 Python 函数/类定义。提取的 973 条指标记录包含多个层级的重复汇总，**不是 973 个实验**。文件与 SHA256、JSON 路径、符号行号在 `evidence/`，大权重、依赖包正文和无关凭证不参与内容分析。

## 总体计算链路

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

## 核心模块逐项读码索引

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



## 实际验证范围

GradCache核心同源审计、小模型梯度对照、CPU/Gloo分布式测试、真实processor位比较、真实8GPU预检及正式评分是不同层级。不能用CPU玩具模型通过替代真实模型全部训练正确；不能从源码存在推出某项测试已经执行。最新分辨率CPU/GPU的确有通过记录，但最终效果仍M。QEV binding和OptionModel部分代码来自远端固定作者源码，本地只可核实其调用接口及历史源码锁，完整内部数学应在接收人具备权限时补读。

## 集中待人工补充材料

1. 正式需求/立项材料、实习职责分配、导师及协作者审核记录、可归属的commit/PR。当前无Git历史，不具备独立作者认定基础。
2. 本地不完整实验的最终远端结果、逐题预测和完成标记；特别是yes/no统一重评、V22历史九项、V24两query、V27字母、V28/V29/V30/V32/V33的最新状态。
3. 最新V22分辨率消融的最终779步checkpoint、holdout及十项比较文件；当前只到启动审计。不能基于时间过去了多久猜测是否完成。
4. 各版本完整环境freeze、镜像digest、硬件与实际GPU小时/成本；只有若干历史环境快照，缺少统一吞吐延迟基线。
5. 训练和评测重叠/近重复审计、多seed及统计显著性、最终九项/七项不退化验证、完整十一项与private榜单结果。
6. 权重与大数据存储的保留期、访问负责人、许可证和离职后访问权限；当前报告不授权复制资产到个人设备或外部平台。

## 证据路径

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
