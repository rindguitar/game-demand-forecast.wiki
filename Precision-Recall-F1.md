# Precision / Recall / F1スコア

分類モデルの評価指標。Accuracy（正解率）だけでは見えない「誤検出」と「見逃し」を別々に測る。

---

## 土台：混同行列（Confusion Matrix）

予測には4パターンある。Positiveを「当てたい対象」とすると：

| | 実際 Positive | 実際 Negative |
|---|---|---|
| **予測 Positive** | TP（True Positive・正解）| FP（False Positive・誤検出）|
| **予測 Negative** | FN（False Negative・見逃し）| TN（True Negative・正解）|

- **TP**: Positiveを正しくPositiveと予測
- **FP**: NegativeなのにPositiveと予測（誤検出）
- **FN**: PositiveなのにNegativeと予測（見逃し）
- **TN**: Negativeを正しくNegativeと予測

---

## Precision（適合率）

```
Precision = TP / (TP + FP)
= 「Positiveと予測したもの」のうち、本当にPositiveだった割合
```

**「網にかかった魚のうち、本当に欲しい魚の割合」= 誤検出の少なさ**。

Precisionが低い = FP（誤検出）が多い = 「Positiveと言うけど、よく外す」。

---

## Recall（再現率）

```
Recall = TP / (TP + FN)
= 「本当にPositiveなもの」のうち、Positiveと予測できた割合
```

**「池にいる欲しい魚のうち、捕まえられた割合」= 取りこぼしの少なさ**。

Recallが低い = FN（見逃し）が多い = 「Positiveを見逃しがち」。

---

## PrecisionとRecallはトレードオフ

```
厳しく「よほど確実な時だけPositive」と判定
  → 誤検出減る（Precision↑）
  → でも見逃し増える（Recall↓）

緩く「ちょっとでも怪しけりゃPositive」と判定
  → 見逃し減る（Recall↑）
  → でも誤検出増える（Precision↓）
```

両方を同時に上げるのは難しい。**どちらを重視するかは目的次第**。

| 場面 | 重視する指標 | 理由 |
|---|---|---|
| 病気の検査 | Recall | 見逃したら命に関わる |
| スパム判定 | Precision | 大事なメールを誤って消したくない |

---

## F1スコア

PrecisionとRecallの**バランスを1つの数字**にまとめたもの。

```
F1 = 2 × (Precision × Recall) / (Precision + Recall)
```

これは **調和平均** で、片方が極端に低いとF1も低くなる。「両方そこそこ高くないと良い点が出ない」指標。**総合力**を見たいときに使う。

---

## Accuracyとの根本的な違い

| 指標 | 見ているもの |
|---|---|
| **Accuracy** | 全体の正解率（PositiveもNegativeもまとめて）= (TP+TN) / 全体 |
| **Precision / Recall** | 特定クラス（Positive）に注目した正解の質 |

Accuracyは「全部まとめた大雑把な点数」。Precision/Recallは「Positiveについて、誤検出と見逃しを別々に見る細かい点数」。

### Accuracyの落とし穴（クラス不均衡）

データが偏っていると、Accuracyは当てにならない。

```
例: Positive 1900件 + Negative 100件（偏ったデータ）
モデルが全部「Positive」と答えるだけで…
  Accuracy = 1900/2000 = 95%
  → でもNegativeを1件も当てていない（Recall for Negative = 0%）
  → 高得点に見えるが、実は使い物にならない
```

このようなケースでは Precision/Recall を見ないと真の性能が分からない。

---

## まとめ

| 指標 | 一言 | 低いとき |
|---|---|---|
| Precision | 誤検出の少なさ | FPが多い |
| Recall | 見逃しの少なさ | FNが多い |
| F1 | 両者のバランス | どちらかが低い |
| Accuracy | 全体の正解率 | クラス不均衡に弱い |

---

## このプロジェクトでの登場場面

- 感情分析モデルの評価で算出（`src/nlp/evaluation.py`）
- 誤分類分析で FP（NegativeをPositiveと誤認）/ FN（PositiveをNegativeと誤認）を分類（[Issue #19](https://github.com/rindguitar/game-demand-forecast/issues/19)）
  - FPが多い = Precisionが下がる方向
  - FNが多い = Recallが下がる方向

## 関連ドキュメント

- **[汎化性能（Generalization）](Generalization)** - Test Accuracyで測る対象
- **[対照実験（Controlled Experiment）](Controlled-Experiment)** - モデル比較の設計
