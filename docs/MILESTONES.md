# Milestones — DeepSpeedExamples (TAS-managed fork)

実行用の作業一覧。目的は [../PURPOSE.md](../PURPOSE.md)、現行ゴールと次の作業は [GOAL.md](GOAL.md)、手順は [DOT.md](DOT.md) の所管。

## Ready Work

### Work DS-TESTGUARD-001
Status: ready
Task: 追跡対象の pytest suite（training/HelloDeepSpeed/tests, training/opsd/tests と training/opsd/test_student_autotp_zero3.py / test_teacher_autotp_zero3.py, training/autotp_equivalence/tests, benchmarks/inference/deepspeedometer/tests, compression/reasoning_aware_compression/tests）について、torch 等の必須依存が無い環境での collection error を pytest.importorskip 等の明示的な依存skip に変える。依存がある環境での挙動は変えない。
Acceptance: `/usr/bin/python3 -m pytest training/HelloDeepSpeed/tests training/opsd/tests training/opsd/test_student_autotp_zero3.py training/opsd/test_teacher_autotp_zero3.py training/autotp_equivalence/tests benchmarks/inference/deepspeedometer/tests compression/reasoning_aware_compression/tests -p no:randomly` が collection error 0 で exit 0 し、依存不足は skip として報告される。修正対象外の失敗が残る場合は原因を記録する。

## Evidence

- 2026-12-16, commit `0c6dd5e`: 上記 suite 一式を TAS 実行環境（python3.12, torch/deepspeed/transformers 非導入）で `/usr/bin/python3 -m pytest ... -p no:randomly` にかけた結果、11 collection errors、すべて `ModuleNotFoundError: No module named 'torch'`。
