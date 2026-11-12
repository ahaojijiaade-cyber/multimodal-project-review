# 证据索引与核查边界

审计日期：2026-11-12。仅本地只读扫描；没有连接远端、运行项目训练／推理／测试或下载。

## 扫描统计

| 项目 | 值 |
|---|---|
| audit_date | 2026-11-12 |
| scope | Local workspace only; no network or project code execution |
| files | 3801 |
| code_files | 1073 |
| top_level_entries | 165 |
| complete_result_records | 43 |
| distinct_model_labels | 31 |
| metric_cells | 412 |
| git_has_head | False |
| evidence_limit | Complete summaries are not a fresh rerun; result records are NOT independent training experiments. |

## 证据等级

与主报告统一：A：当前可读代码或结构化数据的静态核查／复算；B：有运行／校验记录的历史结果，本次未重演；C：README等文档报告；D：只有代码、配置或启动存在，缺完成证据；H：研究假设；M：缺失。A 不等于本次重新训练验证。

## Git 限制

`git rev-parse --verify HEAD` 失败；当前分支没有提交，`git ls-files` 为空。不能恢复可信提交时间线，不能据目录用户名判定代码作者。详见 `git_audit.json`（原授权工作区，未上传）。

## 顶层文件结构

| 目录／根文件 | 文件数 |
|---|---|
| add_input_hash_guard.py | 1 |
| all_training_rows.py | 1 |
| aokvqa_wemm_queryonly_20261027 | 4 |
| audit_v30_vs_mentor_v6_20261104 | 14 |
| audit_wemm_mentor9_20261103 | 5 |
| benchmark | 8 |
| benchmark_downloads_20261028 | 6 |
| benchmark_mme_resume_20261029 | 7 |
| bootstrap_v06.py | 1 |
| check_iteration.py | 1 |
| compact_checkpoint.py | 1 |
| compare_train_lengths.py | 1 |
| configure_v02_env.py | 1 |
| configure_v04_restart.py | 1 |
| configure_v07_training.py | 1 |
| convert_finevision_to_train.py | 1 |
| diagnose_aokvqa_20261027 | 4 |
| download_coco_ranges.py | 1 |
| download_upload_llava.sh | 1 |
| epoch2_continuations | 21 |
| eval_historical_px512_20261022 | 10 |
| eval_mcq9_only_cutover_20261022 | 5 |
| eval_mcq9_px512_20261022 | 10 |
| eval_mentor_mcq9_px1843200_20261022 | 12 |
| eval_round_20261022 | 12 |
| eval_screenshot14_yesno_mentor9_20261106 | 2 |
| eval_v01_nativeqwen | 6 |
| eval_v02_highres | 2 |
| eval_v22_two_modes_20261110 | 2 |
| eval_v23_allchoices_20261101 | 29 |
| eval_v23_v25_mcq_20261101 | 33 |
| eval_v24_two_modes_20261102 | 24 |
| eval_v27_letter_native_20261102 | 20 |
| eval_v28_v30_mentorv6_20261105 | 9 |
| eval_v29_v32_mentor9_20261106 | 7 |
| eval_v30_mentorv6_yesno_20261105 | 7 |
| eval_v32_user_protocol_20261106 | 1 |
| eval_v32_user_yesno_20261106 | 2 |
| explicit_neg_training_20261029 | 35 |
| explicit_pair_variants_20261101 | 42 |
| finalize_and_launch_v02.py | 1 |
| finalize_v04.py | 1 |
| finalize_v06.py | 1 |
| fix_v04_launcher.py | 1 |
| gpu_startup_guard_simple.py | 1 |
| inspect_restart_state.py | 1 |
| inspect_v04.py | 1 |
| jev_diagnostics_20261027 | 7 |
| jev_qev_initializations_20261111 | 13 |
| jev_qevdata_20261111 | 14 |
| launch_fourcard_recovery.py | 1 |
| launch_guarded_training.py | 1 |
| launch_v04.py | 1 |
| launch_v05.py | 1 |
| launch_v06.py | 1 |
| length_filter_audit | 3 |
| make_visualgenom_300k.py | 1 |
| mcq_all_known_v02_20261029 | 24 |
| mcq_two_tables_20261029 | 6 |
| mcq_union_all_completed_20261029 | 23 |
| native_mcq4_eval_20261028 | 19 |
| native_mcq_20261026 | 22 |
| nccl_v05.py | 1 |
| outputs | 53 |
| pause_v05.py | 1 |
| prepare_supplement_data.py | 1 |
| prepare_v04.py | 1 |
| prepare_v05.py | 1 |
| prepare_v06.py | 1 |
| prepare_v08_all_data.py | 1 |
| protect_v08_resume.py | 1 |
| public_wemm_qa10_20261022 | 15 |
| qa10_eval_20261022 | 11 |
| qa10_jev_joint_20261022 | 12 |
| qa10_mcq_compare_20261026 | 28 |
| qa10_mcq_v09e1_addendum_20261026 | 14 |
| qa10_mentor_joint_jev6_20261027 | 15 |
| qa10_percandidate_all7_20261026 | 16 |
| qa10_two_query_modes_all8_20261026 | 20 |
| qa10_v09_epochs_allchoices_20261027 | 16 |
| qa10_verified_native_20261023 | 12 |
| qev_author_recipe_20261110 | 25 |
| qev_environment_20261109 | 10 |
| qev_mentor_reproduction_20261110 | 5 |
| qev_mind2web_analysis_20261110 | 22 |
| qev_original_eval_20261110 | 19 |
| qev_repro_data_20261106 | 7 |
| qev_v22_resolution_20261112 | 13 |
| qev_warm_initializations_20261112 | 40 |
| qwen35_base_independent_20261102 | 42 |
| record_iteration.py | 1 |
| recover_v28_v29_v30_20261103 | 3 |
| recovery_20261021 | 11 |
| reports | 7 |
| research_qwen35_base_20261102 | 2 |
| run_training_guard.py | 1 |
| setup_fourcard_recovery.py | 1 |
| setup_iteration.py | 1 |
| setup_v02.py | 1 |
| smoke_restarted_training.py | 1 |
| smoke_v04.py | 1 |
| smoke_v05.py | 1 |
| smoke_v06.py | 1 |
| smoke_v08_fresh_mentor.py | 1 |
| stop_suspended_v05.py | 1 |
| stop_v07_for_full_retrain.py | 1 |
| supplement_rows.py | 1 |
| test_20261028_addendum | 10 |
| test_aokvqa_pair_20261027 | 3 |
| test_causal_v02.py | 1 |
| test_fla_v02.py | 1 |
| test_phase_sampler.py | 1 |
| test_sampler_v06.py | 1 |
| test_two_node_nccl.py | 1 |
| train2017.zip.parts | 2289 |
| training_launch_recovery_reference_20261027.txt | 1 |
| transformers_candidates | 5 |
| v06_resume.py | 1 |
| v08_eval_8gpu | 6 |
| v08_eval_all | 4 |
| v08_eval_marker | 6 |
| v09_v10_eval_v01 | 11 |
| v09_v11_eval_v02 | 9 |
| v09_wemm_pretrain_v139 | 8 |
| v10_epoch2_eval_v03 | 9 |
| v10_v08_px512 | 10 |
| v11_vit_lora | 9 |
| v12_v10_lr1e5 | 28 |
| v13_v09_lr1e5 | 32 |
| v14_v09_vit_lora | 33 |
| v15_v10_lengthclean432w | 2 |
| v16_v09_lengthclean432w | 17 |
| v17_eval_mentor_highres_20261022 | 3 |
| v17_eval_v01 | 9 |
| v17_eval_v02 | 15 |
| v17_mentor_v139_exact | 17 |
| v18_v10_mentor_plus4 | 19 |
| v19_mcq9_allchoices_20261027 | 9 |
| v19_v17_px512 | 6 |
| v20_v11_semantic16 | 14 |
| v21_native_mcq7_eval_20261029 | 17 |
| v21_native_mcq7_questiononly_20261029 | 20 |
| v21_v22_wemm_query_choices_20261027 | 18 |
| v22_v24_embedding_direct_20261112 | 12 |
| v30_mentor9_user7_20261104 | 7 |
| v30_mentor_v6_eval_only_20261104 | 7 |
| v30_v23_data_only_20261102 | 9 |
| v31_mentor_v6_repro_20261104 | 12 |
| v32_jev_mentor_v7_20261105 | 37 |
| v32_jev_mentor_v7_px512_20261105 | 9 |
| v32_native_resolution_probe_20261105 | 7 |
| v33_v24_data_only_20261109 | 7 |
| validate_dataset_v04.py | 1 |
| validate_loader_v04.py | 1 |
| verify_compact_snapshot.py | 1 |
| vqav2_change_format | 4 |
| wemm_mcq_allchoices_20261026 | 16 |
| wemm_mcq_paired_20261026 | 14 |
| wemm_mentor9_exact_20261104 | 5 |
| wemm_official_direct_20261111 | 10 |
| wemm_train_environment.json | 1 |
| wemm_train_requirements.txt | 1 |
| wemm_wheels | 3 |
| wemm_wheels_latest | 1 |
| wemm_wheels_py310 | 57 |

## 结果证据与数值入口

| 记录 | 模型 | 协议 | 项数 | 宏平均% | 本地证据 | JSON定位 |
|---|---|---|---|---|---|---|
| R001 | v09E1 | M9-20261022／带教解析／1,843,200px | 9 | 63.693332 | `reports/mcq9_20261022_8d8dcf22/campaign_summary.json`（原授权工作区，未上传） | /experiments/v09E1 |
| R002 | v09E2 | M9-20261022／带教解析／1,843,200px | 9 | 64.246002 | `reports/mcq9_20261022_8d8dcf22/campaign_summary.json`（原授权工作区，未上传） | /experiments/v09E2 |
| R003 | v10E1 | M9-20261022／带教解析／1,843,200px | 9 | 66.339607 | `reports/mcq9_20261022_8d8dcf22/campaign_summary.json`（原授权工作区，未上传） | /experiments/v10E1 |
| R004 | v10E2 | M9-20261022／带教解析／1,843,200px | 9 | 65.077388 | `reports/mcq9_20261022_8d8dcf22/campaign_summary.json`（原授权工作区，未上传） | /experiments/v10E2 |
| R005 | v11E1 | M9-20261022／带教解析／1,843,200px | 9 | 66.079856 | `reports/mcq9_20261022_8d8dcf22/campaign_summary.json`（原授权工作区，未上传） | /experiments/v11E1 |
| R006 | v12E1 | M9-20261022／带教解析／1,843,200px | 9 | 64.917130 | `reports/mcq9_20261022_8d8dcf22/campaign_summary.json`（原授权工作区，未上传） | /experiments/v12E1 |
| R007 | v13E1 | M9-20261022／带教解析／1,843,200px | 9 | 63.209408 | `reports/mcq9_20261022_8d8dcf22/campaign_summary.json`（原授权工作区，未上传） | /experiments/v13E1 |
| R008 | v14E1 | M9-20261022／带教解析／1,843,200px | 9 | 63.361137 | `reports/mcq9_20261022_8d8dcf22/campaign_summary.json`（原授权工作区，未上传） | /experiments/v14E1 |
| R009 | v15 | M9-20261022／带教解析／1,843,200px | 9 | 65.400635 | `reports/mcq9_20261022_8d8dcf22/campaign_summary.json`（原授权工作区，未上传） | /experiments/v15 |
| R010 | v16 | M9-20261022／带教解析／1,843,200px | 9 | 63.168074 | `reports/mcq9_20261022_8d8dcf22/campaign_summary.json`（原授权工作区，未上传） | /experiments/v16 |
| R011 | v18 | M9-20261022／带教解析／1,843,200px | 9 | 65.262770 | `reports/mcq9_20261022_8d8dcf22/campaign_summary.json`（原授权工作区，未上传） | /experiments/v18 |
| R012 | v19 | M9-20261022／带教解析／1,843,200px | 9 | 64.148648 | `reports/mcq9_20261022_8d8dcf22/campaign_summary.json`（原授权工作区，未上传） | /experiments/v19 |
| R013 | officialWeMM2B | M9-20261029／parser-v02／question_only | 9 | 66.617671 | `mcq_two_tables_20261029/snapshot/mentor9.json`（原授权工作区，未上传） | /rows/0 |
| R014 | officialWeMM2B | M9-20261029／parser-v02／all_choices | 9 | 69.072761 | `mcq_two_tables_20261029/snapshot/mentor9.json`（原授权工作区，未上传） | /rows/1 |
| R015 | v09E1 | M9-20261029／parser-v02／question_only | 9 | 64.298240 | `mcq_two_tables_20261029/snapshot/mentor9.json`（原授权工作区，未上传） | /rows/2 |
| R016 | v09E1 | M9-20261029／parser-v02／all_choices | 9 | 63.279836 | `mcq_two_tables_20261029/snapshot/mentor9.json`（原授权工作区，未上传） | /rows/3 |
| R017 | v21 | M9-20261029／parser-v02／all_choices | 9 | 65.975737 | `mcq_two_tables_20261029/snapshot/mentor9.json`（原授权工作区，未上传） | /rows/4 |
| R018 | v04 | M9-20261029／parser-v02／joint | 9 | 65.539839 | `mcq_two_tables_20261029/snapshot/mentor9.json`（原授权工作区，未上传） | /rows/5 |
| R019 | v06 | M9-20261029／parser-v02／joint | 9 | 65.490148 | `mcq_two_tables_20261029/snapshot/mentor9.json`（原授权工作区，未上传） | /rows/6 |
| R020 | v08 | M9-20261029／parser-v02／joint | 9 | 65.859691 | `mcq_two_tables_20261029/snapshot/mentor9.json`（原授权工作区，未上传） | /rows/7 |
| R021 | v10E1 | M9-20261029／parser-v02／joint | 9 | 66.362400 | `mcq_two_tables_20261029/snapshot/mentor9.json`（原授权工作区，未上传） | /rows/8 |
| R022 | v10E2 | M9-20261029／parser-v02／joint | 9 | 64.644102 | `mcq_two_tables_20261029/snapshot/mentor9.json`（原授权工作区，未上传） | /rows/9 |
| R023 | v11E1 | M9-20261029／parser-v02／joint | 9 | 66.045197 | `mcq_two_tables_20261029/snapshot/mentor9.json`（原授权工作区，未上传） | /rows/10 |
| R024 | v12E1 | M9-20261029／parser-v02／joint | 9 | 64.657188 | `mcq_two_tables_20261029/snapshot/mentor9.json`（原授权工作区，未上传） | /rows/11 |
| R025 | v15 | M9-20261029／parser-v02／joint | 9 | 65.156670 | `mcq_two_tables_20261029/snapshot/mentor9.json`（原授权工作区，未上传） | /rows/12 |
| R026 | v18 | M9-20261029／parser-v02／joint | 9 | 65.159962 | `mcq_two_tables_20261029/snapshot/mentor9.json`（原授权工作区，未上传） | /rows/13 |
| R027 | v23 | MCQ15-20261101／question_only | 15 | 70.652142 | `eval_v23_v25_mcq_20261101/snapshot/final/summary.json`（原授权工作区，未上传） | /models/v23 |
| R028 | v25 | MCQ15-20261101／joint | 15 | 71.856388 | `eval_v23_v25_mcq_20261101/snapshot/final/summary.json`（原授权工作区，未上传） | /models/v25 |
| R029 | v30 | mentor-v6-exact-eval／without_choices | 9 | 67.651720 | `audit_v30_vs_mentor_v6_20261104/paired_retest/summary.json`（原授权工作区，未上传） | /datasets/without_choices |
| R030 | v30 | mentor-v6-exact-eval／with_choices | 9 | 65.287486 | `audit_v30_vs_mentor_v6_20261104/paired_retest/summary.json`（原授权工作区，未上传） | /datasets/with_choices |
| R031 | JEV-QEVdata/qwen352b | QEV-public10／JEV原生 | 10 | 67.564173 | `jev_qev_initializations_20261111/combined_results_final.json`（原授权工作区，未上传） | /jev_experiments/0 |
| R032 | JEV-QEVdata/wemm2b | QEV-public10／JEV原生 | 10 | 68.375148 | `jev_qev_initializations_20261111/combined_results_final.json`（原授权工作区，未上传） | /jev_experiments/1 |
| R033 | JEV-QEVdata/v24 | QEV-public10／JEV原生 | 10 | 69.720121 | `jev_qev_initializations_20261111/combined_results_final.json`（原授权工作区，未上传） | /jev_experiments/2 |
| R034 | JEV-QEVdata/v22 | QEV-public10／JEV原生 | 10 | 69.302584 | `jev_qev_initializations_20261111/combined_results_final.json`（原授权工作区，未上传） | /jev_experiments/3 |
| R035 | officialWeMM2B | QEV-public10／question_only | 10 | 62.226234 | `jev_qev_initializations_20261111/combined_results_final.json`（原授权工作区，未上传） | /original_official_wemm/0 |
| R036 | officialWeMM2B | QEV-public10／all_choices | 10 | 65.538220 | `jev_qev_initializations_20261111/combined_results_final.json`（原授权工作区，未上传） | /original_official_wemm/1 |
| R037 | releasedQEV | QEV-public10／native | 10 | 74.318308 | `qev_original_eval_20261110/comparison.json`（原授权工作区，未上传） | /benchmarks |
| R038 | QEV/raw-Qwen | QEV-public10／native | 10 | 72.761088 | `qev_original_eval_20261110/comparison.json`（原授权工作区，未上传） | /benchmarks |
| R039 | QEV/public-recipe-official-init | QEV-public10／native | 10 | 74.396998 | `qev_author_recipe_20261110/subset-scores.json`（原授权工作区，未上传） | /benchmarks |
| R040 | QEV/warm-v22 | QEV-public10／native | 10 | 73.139884 | `qev_warm_initializations_20261112/results_final.json`（原授权工作区，未上传） | /results/v22 |
| R041 | QEV/warm-v24 | QEV-public10／native | 10 | 73.106520 | `qev_warm_initializations_20261112/results_final.json`（原授权工作区，未上传） | /results/v24 |
| R042 | QEV/warm-wemm2b | QEV-public10／native | 10 | 72.684871 | `qev_warm_initializations_20261112/results_final.json`（原授权工作区，未上传） | /results/wemm2b |
| R043 | v24 | QEV-public10／embedding-direct-all_choices | 10 | 66.901642 | `v22_v24_embedding_direct_20261112/results_latest.json`（原授权工作区，未上传） | /experiments/0 |

完整清单见 `file_inventory.json`（原授权工作区，未上传），Python 类／函数与行号见 `code_symbols.json`（原授权工作区，未上传）。仅文本小文件计算 SHA256；大模型、压缩包、训练图像没有复制或逐个重算哈希。
