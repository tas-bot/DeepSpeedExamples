# DOT — DeepSpeedExamples worker instructions

現行のゴールと次の作業は [GOAL.md](GOAL.md)、受入条件は [MILESTONES.md](MILESTONES.md)、
リポジトリ目的は [../PURPOSE.md](../PURPOSE.md) を参照。本書は作業手順の索引である。

## 対象と前提

- 本リポジトリは [microsoft/DeepSpeedExamples](https://github.com/microsoft/DeepSpeedExamples) の TAS 管理fork。例そのものは upstream の構成に従う。
- TAS 実行環境には `torch` / `deepspeed` / `transformers` が無い（`/usr/bin/python3` 3.12 + pytest + stdlib のみ）。GPU 学習・推論は実行しない。
- 検証はこの環境で完結する単体テスト・静的検査に限定する。

## 実行コマンド

- pytest（依存なしで動く suite のみ）:
  `/usr/bin/python3 -m pytest <suite path> -p no:randomly`
- pre-commit（applications/DeepSpeed-Chat 向けの yapf / flake8 / check-license）:
  `pre-commit run --files <files>`
- AGENTS 接続検証（bundle 側 checker）:
  `python3 <pinned-skill-source>/tools/check_agents_wiring.py <repo root>`（exit 0 が正常）
- commit guard: `python3 tools/commit_guard.py`（commit-msg hook から同一判定が走る）

## 検証手順

1. 変更前に対象 suite を実行して現状を記録する（collection error / skip / fail の内訳）。
2. 変更後に同一コマンドで再実行し、意図した変化だけが起きたことを確認する。
3. 例のコード・スクリプトを変えた場合は、該当ディレクトリの README との整合を確認する。

## 安全境界

- upstream の例の削除・機能変更はしない。品質保証（skip 整備、guard、docs）に限る。
- `applications/DeepSpeed-Chat/` の .py/.sh は scripts/check-license.py の 3 行ライセンスヘッダー規約の対象。
- 現行 Work ([DS-TESTGUARD-001](MILESTONES.md#work-ds-testguard-001)) 以外の作業を開始しない。受入は MILESTONES.md の Acceptance が正本。

## ハンドオフ

- 変更は `tas/auto/*` ブランチから tas-bot fork へ非draft PR で公開し、既存の TAS merge scope に渡す（直接mergeしない）。
- 受入済みの結果は MILESTONES.md の該当 Work に証拠付きで記録し、GOAL.md の Next Action を次の作業へ進める。
