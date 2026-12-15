# AGENTS — DeepSpeedExamples (TAS-managed fork)

## 作業の入口

- リポジトリ目的と成功条件: [PURPOSE.md](PURPOSE.md)
- 現行ゴールと次の作業: [docs/GOAL.md](docs/GOAL.md)
- 実行用マイルストーンと受入条件: [docs/MILESTONES.md](docs/MILESTONES.md)
- 作業手順・検証コマンド・安全境界: [docs/DOT.md](docs/DOT.md)

本リポジトリには ORDER.md / EVAL.md / LOOP.md を個別に置かない。
計画と受入条件の正本は [docs/GOAL.md](docs/GOAL.md) と [docs/MILESTONES.md](docs/MILESTONES.md) であり、
継続作業の指定は [docs/DOT.md](docs/DOT.md) が案内する（TAS 標準の配置）。

## 作業原則

- upstream の例の構成・ライセンス規約（`scripts/check-license.py`）を維持する。
- TAS 実行環境（torch 非導入）で検証できる変更だけを着手する。GPU 学習・推論は実行しない。
- 変更は最小差分で行い、`tas/auto/*` ブランチから tas-bot fork へ非draft PR で公開して既存merge scope に渡す。

- 共通運用の仕組みへの接続: 共通の配置・形式・profile・skill呼出契約は tas-repository-standard（`registry/standards.yaml`）が所有し、標準の維持と適用は `repository-standard-maintenance` skill に従う。本ファイルはその接続点であり、共通ルールは複製しない。接続は `tools/check_agents_wiring.py` で検証する。
