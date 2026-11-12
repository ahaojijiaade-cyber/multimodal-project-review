# 项目总览与研发过程

## 阅读边界与证据分级

本报告仅面向授权团队内部，审计日期为 2026-11-12（Asia/Shanghai）。本次只读取当前本地 Workspace，并写入 `docs/project_review/`；未连接服务器、未启动训练或评测、未安装依赖、未下载数据、未使用外部服务。服务器路径是已有记录中的引用，不代表本次确认服务器仍存在或节点仍可用。未复制模型权重、训练样本或截图到报告目录。

证据分为：**A：本次静态核查或从现存结构化文件复算；B：带运行/校验/完成标记的历史审计及结果快照；C：README 等历史文档报告；D：代码存在，但无相应完成证据；H：待验证假设；M：缺失。** A 不等于重新运行了模型，B 也不等于当前远端状态。指标单位统一说明：accuracy 的 0–1 数值转为百分数，绝对差用百分点，相对提升用差值除以明确基线。

当前 Git `main` 没有任何提交，`git ls-files` 为空。目录命名日期、文件修改时间和文档内部时间可形成线索，不能替代提交历史或证明个人作者身份。源码和导师快照混存，文件所有权、当前目录用户名及脚本生成行为均不能自动推导为个人原创。

本地索引覆盖 106 个顶层资料目录、1,512 个文件；23 份配置快照、83 份 README、2,334 个顶层 Python 函数/类定义。提取的 973 条指标记录包含多个层级的重复汇总，**不是 973 个实验**。文件与 SHA256、JSON 路径、符号行号在 `evidence/`，大权重、依赖包正文和无关凭证不参与内容分析。
## 背景、目标与问题定义

工作区呈现的是多模态选择决策研究及其数据、训练和评测工程，而非已经上线的业务应用。没有可核验的产品需求单、客户验收或线上收益记录，因此不能把算法分数写成业务收入或生产服务改进。可还原的任务是：将图像与问题映射到可比较的表示，在候选答案中做选择；比较独立 embedding、联合 JEV 和原生 QEV 决策方式，并解释导师实现、官方模型与本地实验之间的差距。

早期需求集中在大规模混合问答训练能否增强选择能力、拼接选项是否有效、困难负例是否改善区分能力。后续暴露出更基础的问题：同属 Qwen3.5-2B 架构不代表同一训练起点；同一个“拼选项”名称可能对应不同向量读取位置；同一个评测集可能被转成自建四选一；相同权重也可能因提示、精度、解析与 batch 得到不同分数。因此项目逐渐从单纯堆训练版本，演进为训练路线对照、评测协议取证、可恢复实验工程及错题驱动的消融研究。

可操作的研究目标有三层。第一层是使数据转换、负例接入和多卡训练真正跑通；第二层是建立可以复核的同口径评测；第三层是在导师九项、用户七项不退化的约束下，提高 Decision Index 相关公开集合的表现。第三层涉及跨集合泛化和完整榜单私人部分，目前不能宣布整体达成。当前最完整的新结果是 QEV 十项子集，不能替代原九项、七项或完整榜单验证。

技术挑战包括：数百万样本与多种图片/文本格式对齐；不同 rank 文档数不等的对比学习；大模型小显存梯度重算；候选与图上字母保持一致；预训练权重、tokenizer 和向量读出语义绑定；节点替换与检查点完整性；最终从多个历史汇总中找出真正可比较的实验。

设计理由的证据边界：没有正式立项或会议决策记录。报告根据代码约束解释技术设计适配性；未经文档明确支持的当时动机，均不作为已确认的个人决策历史。早期v01～v08主要可见构建/启动/恢复辅助文件，不能仅凭脚本存在认定所有版本已完成。

## 六个工作包与依赖

| 工作包 | 主要目录/入口 | 功能 | 完成与证据 |
| --- | --- | --- | --- |
| P1 数据构建与管理 | vqav2_change_format/; convert_finevision_to_train.py; explicit_neg_training_20261029/data/; benchmark_downloads_20261028/ | 转换、精确负例关联、Arrow、图片/清单校验 | 格式代码A；440w关联统计B/C；远端全量文件未复核 |
| P2 WeMM独立编码研究 | v09_wemm_pretrain_v139/; v10_v08_px512/; v21_v22_wemm_query_choices_20261027/; explicit_neg_training_20261029/ | 标准query、query拼选项、跨卡文档池、GradCache | 核心实现A；历史版本完成情况不一 |
| P3 JEV与输出形式研究 | v11_vit_lora/; explicit_pair_variants_20261101/; v32_jev_mentor_v7_px512_20261105/; jev_qevdata_20261111/ | 联合候选读出、答案侧拼问题、字母监督、Base对照 | JEV-QEV数据四组有完整B；其他按快照 |
| P4 评测与协议审计 | qa10_*/; mcq_*/; eval_*/; audit_*/; outputs/code_comparison_v12_20261030/ | 集合适配、九项/七项表、解析/大小写/模板与权重审计 | 部分完整、部分仅代码/部分结果 |
| P5 QEV复现及初始化对比 | qev_environment_20261109/; qev_mentor_reproduction_20261110/; qev_author_recipe_20261110/; qev_warm_initializations_20261112/ | 原始Qwen/WeMM/V22/V24的QEV/JEV对照与原版比较 | 14个十项结果条件可追溯，详见03 |
| P6 实验运行与诊断 | recovery_20261021/; launch_guarded_training.py; run_training_guard.py; qev_mind2web_analysis_20261110/; qev_v22_resolution_20261112/ | 节点、锁、恢复、RGB故障、Mind2Web诊断、分辨率消融 | 历史恢复与检查B；最新消融仅启动证据，无最终成绩 |

## 系统架构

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

数据模块为全部路线提供逻辑一致的样本；运行工程为训练、评测提供资源与恢复边界；评测审计反过来决定模型差异是否具有可比性。独立embedding、JEV和QEV是方法分支，不是彼此可以随意换评测器的同一模型。

## 研发时间线

| 时间线索 | 阶段 | 证据含义 |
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

## 当前状态

QEV十项14个结果条件可追溯；V23/V25历史15项对比快照30/30完成。多个其他历史集合只保存部分单元格；最新分辨率只保存启动10/779及预检。没有生产部署、完整private榜单或多seed整体泛化结论。

## 完整目录与功能映射

以下由本次元数据扫描生成，目录归类是组织索引，不代替已阅读核心代码的依赖分析。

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

## 根目录脚本

根目录包含数据转换、版本创建、恢复、guard和预检辅助脚本；全部文件列于file_inventory.json，顶层函数及行号列于symbol_index.json。后期复用入口应以独立run config/pipeline为准，不直接执行早期launch/stop脚本。

## 集中待人工补充材料

1. 正式需求/立项材料、实习职责分配、导师及协作者审核记录、可归属的commit/PR。当前无Git历史，不具备独立作者认定基础。
2. 本地不完整实验的最终远端结果、逐题预测和完成标记；特别是yes/no统一重评、V22历史九项、V24两query、V27字母、V28/V29/V30/V32/V33的最新状态。
3. 最新V22分辨率消融的最终779步checkpoint、holdout及十项比较文件；当前只到启动审计。不能基于时间过去了多久猜测是否完成。
4. 各版本完整环境freeze、镜像digest、硬件与实际GPU小时/成本；只有若干历史环境快照，缺少统一吞吐延迟基线。
5. 训练和评测重叠/近重复审计、多seed及统计显著性、最终九项/七项不退化验证、完整十一项与private榜单结果。
6. 权重与大数据存储的保留期、访问负责人、许可证和离职后访问权限；当前报告不授权复制资产到个人设备或外部平台。

## 主证据目录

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
