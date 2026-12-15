# PURPOSE — DeepSpeedExamples

## 目的

[microsoft/DeepSpeedExamples](https://github.com/microsoft/DeepSpeedExamples) の TAS 管理forkとして、
DeepSpeed の training / inference / compression / benchmark / application 例を維持し、
重依存（torch / deepspeed 等）を持たない TAS 実行環境でも検証できる品質保証を追加する。

## 非目標

- DeepSpeed 本体の開発・改造（本体は upstream の所管）
- GPU 学習・推論の実行（TAS 実行環境は torch 非導入）
- upstream の例の構成変更・削除、および例としての動作の変更

## 成功条件

- 追跡対象の pytest suite が、依存不足時に collection error ではなく明示的な skip として扱える
- 変更は TAS 標準の公開経路（tas-bot fork への非draft PR）で着地し、既存merge scope に渡す
