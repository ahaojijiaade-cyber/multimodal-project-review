# 项目交接与复现指南

## 阅读边界与证据分级

本报告仅面向授权团队内部，审计日期为 2026-11-12（Asia/Shanghai）。本次只读取当前本地 Workspace，并写入 `docs/project_review/`；未连接服务器、未启动训练或评测、未安装依赖、未下载数据、未使用外部服务。服务器路径是已有记录中的引用，不代表本次确认服务器仍存在或节点仍可用。未复制模型权重、训练样本或截图到报告目录。

证据分为：**A：本次静态核查或从现存结构化文件复算；B：带运行/校验/完成标记的历史审计及结果快照；C：README 等历史文档报告；D：代码存在，但无相应完成证据；H：待验证假设；M：缺失。** A 不等于重新运行了模型，B 也不等于当前远端状态。指标单位统一说明：accuracy 的 0–1 数值转为百分数，绝对差用百分点，相对提升用差值除以明确基线。

当前 Git `main` 没有任何提交，`git ls-files` 为空。目录命名日期、文件修改时间和文档内部时间可形成线索，不能替代提交历史或证明个人作者身份。源码和导师快照混存，文件所有权、当前目录用户名及脚本生成行为均不能自动推导为个人原创。

本地索引覆盖 106 个顶层资料目录、1,512 个文件；23 份配置快照、83 份 README、2,334 个顶层 Python 函数/类定义。提取的 973 条指标记录包含多个层级的重复汇总，**不是 973 个实验**。文件与 SHA256、JSON 路径、符号行号在 `evidence/`，大权重、依赖包正文和无关凭证不参与内容分析。

| 工作包 | 主要目录/入口 | 功能 | 完成与证据 |
| --- | --- | --- | --- |
| P1 数据构建与管理 | vqav2_change_format/; convert_finevision_to_train.py; explicit_neg_training_20261029/data/; benchmark_downloads_20261028/ | 转换、精确负例关联、Arrow、图片/清单校验 | 格式代码A；440w关联统计B/C；远端全量文件未复核 |
| P2 WeMM独立编码研究 | v09_wemm_pretrain_v139/; v10_v08_px512/; v21_v22_wemm_query_choices_20261027/; explicit_neg_training_20261029/ | 标准query、query拼选项、跨卡文档池、GradCache | 核心实现A；历史版本完成情况不一 |
| P3 JEV与输出形式研究 | v11_vit_lora/; explicit_pair_variants_20261101/; v32_jev_mentor_v7_px512_20261105/; jev_qevdata_20261111/ | 联合候选读出、答案侧拼问题、字母监督、Base对照 | JEV-QEV数据四组有完整B；其他按快照 |
| P4 评测与协议审计 | qa10_*/; mcq_*/; eval_*/; audit_*/; outputs/code_comparison_v12_20261030/ | 集合适配、九项/七项表、解析/大小写/模板与权重审计 | 部分完整、部分仅代码/部分结果 |
| P5 QEV复现及初始化对比 | qev_environment_20261109/; qev_mentor_reproduction_20261110/; qev_author_recipe_20261110/; qev_warm_initializations_20261112/ | 原始Qwen/WeMM/V22/V24的QEV/JEV对照与原版比较 | 14个十项结果条件可追溯，详见03 |
| P6 实验运行与诊断 | recovery_20261021/; launch_guarded_training.py; run_training_guard.py; qev_mind2web_analysis_20261110/; qev_v22_resolution_20261112/ | 节点、锁、恢复、RGB故障、Mind2Web诊断、分辨率消融 | 历史恢复与检查B；最新消融仅启动证据，无最终成绩 |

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

## 关键数据契约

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

## 已知问题与排查入口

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

## 集中待人工补充材料

1. 正式需求/立项材料、实习职责分配、导师及协作者审核记录、可归属的commit/PR。当前无Git历史，不具备独立作者认定基础。
2. 本地不完整实验的最终远端结果、逐题预测和完成标记；特别是yes/no统一重评、V22历史九项、V24两query、V27字母、V28/V29/V30/V32/V33的最新状态。
3. 最新V22分辨率消融的最终779步checkpoint、holdout及十项比较文件；当前只到启动审计。不能基于时间过去了多久猜测是否完成。
4. 各版本完整环境freeze、镜像digest、硬件与实际GPU小时/成本；只有若干历史环境快照，缺少统一吞吐延迟基线。
5. 训练和评测重叠/近重复审计、多seed及统计显著性、最终九项/七项不退化验证、完整十一项与private榜单结果。
6. 权重与大数据存储的保留期、访问负责人、许可证和离职后访问权限；当前报告不授权复制资产到个人设备或外部平台。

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
