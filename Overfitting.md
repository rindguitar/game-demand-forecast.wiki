# 過学習（Overfitting）とは

**過学習 = 学習データを「暗記」してしまい、新しいデータに対応できなくなる現象**

機械学習において最も避けるべき問題の一つです。

---

## 📚 目次

1. [学校のテストで理解する](#学校のテストで理解する)
2. [機械学習での過学習](#機械学習での過学習)
3. [なぜ過学習は悪いのか](#なぜ過学習は悪いのか)
4. [なぜ過学習が起きるのか](#なぜ過学習が起きるのか)
5. [過学習の見分け方](#過学習の見分け方)
6. [過学習を防ぐ方法](#過学習を防ぐ方法)
7. [まとめ](#まとめ)

---

## 学校のテストで理解する

### ✅ 良い学習（正常な状態）

**太郎くんの勉強法**：
```
1. 教科書の例題を理解する
2. 「なぜこの公式を使うのか」を考える
3. 様々なパターンの問題を解く
```

**結果**：
- 模擬試験: 85点 ✅
- 本番試験: 83点 ✅ ← **ほぼ同じ点数**

**分析**：
- 太郎くんは「数学の本質」を理解している
- 初めて見る問題でも解ける
- 模擬と本番の差が小さい（**汎化性能が高い**）

---

### ❌ 過学習（悪い状態）

**花子さんの勉強法**：
```
1. 模擬試験の問題と解答を丸暗記
2. 「この問題はこの答え」と覚える
3. 理由は考えない
```

**結果**：
- 模擬試験: 98点 ✅ ← **暗記したから満点に近い**
- 本番試験: 65点 ❌ ← **初めての問題は解けない**

**分析**：
- 花子さんは「模擬試験の答え」を暗記しただけ
- 数学の本質を理解していない
- 模擬と本番の差が大きい（**汎化性能が低い**）
- これが **過学習（Overfitting）** の状態

---

## 機械学習での過学習

### Issue #6 Phase 1の例（過学習状態）

```python
# Phase 1結果（1000件 Dataset）
Train Accuracy: 98.43%  # ← 学習データはほぼ完璧
Val Accuracy:   86.67%  # ← 検証データはまあまあ
Test Accuracy:  79.33%  # ← テストデータは低い ❌

Val-Test Gap:   7.34%   # ← 大きい差 = 過学習の証拠
```

**何が起きているか**：

| Dataset | 精度 | 意味 |
|---------|------|------|
| **Train（教科書）** | 98.43% | モデルが学習データを「暗記」してしまった |
| **Val（模擬試験）** | 86.67% | 学習データと似ているので、まあまあ解ける |
| **Test（本番試験）** | 79.33% | 完全に初めてのデータは解けない ❌ |

**問題点**：
- Train精度が高すぎる（98.43%）→ 暗記の兆候
- Val-Test Gap が大きい（7.34%）→ 汎化性能が低い
- 本番（Test）で性能が出ない

---

### Issue #6 Phase 2の例（正常な状態）

```python
# Phase 2結果（5000件 Dataset）
Train Accuracy: 95.64%  # ← 完璧ではない（良いサイン！）
Val Accuracy:   86.36%  # ← 検証データと同レベル
Test Accuracy:  85.70%  # ← テストデータも高い ✅

Val-Test Gap:   0.66%   # ← 小さい差 = 過学習なし
```

**何が起きているか**：

| Dataset | 精度 | 意味 |
|---------|------|------|
| **Train** | 95.64% | 完璧ではない（100%ではない）= 暗記していない |
| **Val** | 86.36% | レビューの「パターン」を理解している |
| **Test** | 85.70% | 初めてのレビューでも正しく分類できる ✅ |

**良い点**：
- Train精度が健全（95.64%）→ パターン学習している
- Val-Test Gap が小さい（0.66%）→ 汎化性能が高い
- 本番（Test）で目標達成（85.70% ≥ 85%）

---

### グラフで見る過学習

```
精度
100% ┤
     │        Train（学習データ）
 95% ┤      ╱─────────────────  ← Phase 1: 98.43%
     │    ╱
 90% ┤  ╱
     │ ╱   Val（検証データ）
 85% ┼────────────────────────  ← Phase 2: 86.36%
     │
 80% ┤
     │        Test（テストデータ）
 75% ┤                          ← Phase 1: 79.33%
     │
     └─────────────────────────
     Phase 1          Phase 2
     (1000件)        (5000件)
```

**Phase 1（過学習）**:
- Train が突出して高い → 暗記
- Test が低い → 汎化性能なし

**Phase 2（正常）**:
- Train, Val, Test が近い → 安定
- Test が高い → 汎化性能あり

---

## なぜ過学習は悪いのか？

### 実践での問題

Issue #6のモデルを本番投入したとき…

#### ❌ 過学習モデル（Phase 1）の場合

```python
# 学習時に見たレビュー
review1 = "Great game! Love it!"
model.predict(review1)  # → POSITIVE ✅（暗記してる）

# 新しいレビュー（本番で来たデータ）
review2 = "Awesome game! Love it!"  # ← ほぼ同じ意味
model.predict(review2)  # → NEGATIVE ❌（見たことないから間違える）

review3 = "Fantastic gameplay and story!"
model.predict(review3)  # → NEGATIVE ❌（これも間違える）
```

**問題点**：
- 本番では「学習データと全く同じレビュー」は来ない
- 少し違うだけで誤判定してしまう
- **実用性がない**（Test Acc 79.33%）

---

#### ✅ 正常なモデル（Phase 2）の場合

```python
# 学習時に見たレビュー
review1 = "Great game! Love it!"
model.predict(review1)  # → POSITIVE ✅

# 新しいレビュー（本番で来たデータ）
review2 = "Awesome game! Love it!"
model.predict(review2)  # → POSITIVE ✅（パターンを理解してる）

review3 = "Fantastic gameplay and story!"
model.predict(review3)  # → POSITIVE ✅（初めてでも正しく判定）

review4 = "Terrible graphics, boring story"
model.predict(review4)  # → NEGATIVE ✅（Negativeも正確）
```

**良い点**：
- 「Positive/Negativeの本質」を理解している
- 初めてのレビューでも正しく分類できる
- **実用性が高い**（Test Acc 85.70%）

---

### 機械学習の目的は「汎化」

| 目的 | 説明 |
|------|------|
| **学習（Training）** | 学習データからパターンを発見する |
| **汎化（Generalization）** | 初めてのデータにも対応できる |
| **過学習の問題** | 汎化できない = 本番で役に立たない |

**重要**：
- 機械学習の価値は「新しいデータに対する予測」
- 学習データの精度100%は意味がない
- **Test精度が全て**

---

## なぜ過学習が起きるのか？

### 原因1: データ量が少なすぎる（最大の原因）

#### Phase 1の問題（1000件 Dataset）

```python
# 学習データ: 700件のみ
# モデルのパラメータ: 66,000,000個（DistilBERT）

# パラメータ数 ÷ データ数 = 94,285
# 1つのデータに対して94,285個のパラメータ！
```

**例え**：
```
10問の問題集（データ）に対して
1000人の家庭教師（パラメータ）をつける

→ 家庭教師が「答えを教える」だけになる（暗記）
→ 新しい問題は解けない
```

---

#### Phase 2の改善（5000件 Dataset）

```python
# 学習データ: 3488件
# モデルのパラメータ: 66,000,000個

# パラメータ数 ÷ データ数 = 18,927
# まだ多いが、Phase 1よりマシ
```

**例え**：
```
50問の問題集に対して
1000人の家庭教師

→ 問題が増えたので「パターン」を教えるようになる
→ 新しい問題も解けるようになる
```

**結果**：
- データ量 5倍増（1000件 → 5000件）
- Test精度 +6.37%改善（79.33% → 85.70%）
- Val-Test Gap -6.68%改善（7.34% → 0.66%）

---

### 原因2: モデルが複雑すぎる

DistilBERTは **66,000,000個のパラメータ** を持つ超高性能モデル。

#### 簡単な例で理解

**タスク**: 「レビューの文字数でPositive/Negativeを判定」

```python
# ✅ シンプルなモデル（パラメータ1個）
def simple_model(review):
    if len(review) > 50:
        return "POSITIVE"  # 長いレビューはPositive
    else:
        return "NEGATIVE"  # 短いレビューはNegative

# 結果: Train 60%, Test 58%（過学習なし）
```

```python
# ❌ 複雑すぎるモデル（パラメータ1000個）
def complex_model(review):
    if review == "Great game!": return "POSITIVE"
    elif review == "Love it!": return "POSITIVE"
    elif review == "Awesome!": return "POSITIVE"
    elif review == "Bad game!": return "NEGATIVE"
    # ... 996個の if 文 ...
    else: return random.choice(["POSITIVE", "NEGATIVE"])

# 結果: Train 100%, Test 50%（過学習）
```

**Issue #6では**：
- DistilBERTは66Mパラメータの超複雑モデル
- 1000件では「暗記」してしまう
- 5000件でようやく「パターン学習」に移行

---

### 原因3: 学習回数（Epoch）が多すぎる

#### 学習の推移

```
Epoch 1: Train 75%, Val 75%  ← パターンを学習中（良い）
Epoch 2: Train 85%, Val 82%  ← まだ良い学習
Epoch 3: Train 95%, Val 86%  ← ベストポイント！✅
Epoch 4: Train 97%, Val 85%  ← 過学習の兆候（Val下がった）
Epoch 5: Train 99%, Val 83%  ← 完全に過学習 ❌
```

**何が起きているか**：
- Epoch 1-3: モデルが「パターン」を学習
- Epoch 4-5: モデルが学習データの「細かい特徴」を暗記
- Val精度が下がる = 汎化性能が低下

---

#### Issue #6のEarly Stopping（過学習防止）

```python
def train_model(model, train_loader, val_loader, patience=2):
    best_val_accuracy = 0.0
    patience_counter = 0

    for epoch in range(10):  # 最大10エポック
        train_loss = train_epoch(model, train_loader, ...)
        val_accuracy = evaluate(model, val_loader, ...)

        if val_accuracy > best_val_accuracy:
            # Val精度が改善 → モデル保存
            best_val_accuracy = val_accuracy
            patience_counter = 0
            save_model(model, "best_model.pth")
            print(f"✅ Best model updated! Val Acc: {val_accuracy}")
        else:
            # Val精度が改善しない → カウント
            patience_counter += 1
            print(f"⚠️ No improvement ({patience_counter}/{patience})")

            if patience_counter >= patience:
                print("🛑 Early stopping triggered!")
                break

    # ベストモデルを復元
    load_model(model, "best_model.pth")
    return model
```

**Phase 2での実行例**：
```
Epoch 1: Val 82.12% → ✅ Best model updated!
Epoch 2: Val 84.89% → ✅ Best model updated!
Epoch 3: Val 86.36% → ✅ Best model updated! (ベスト)
Epoch 4: Val 85.12% → ⚠️ No improvement (1/2)
Epoch 5: Val 84.98% → ⚠️ No improvement (2/2)
→ 🛑 Early stopping triggered!
→ Epoch 3のモデルを採用
```

これにより過学習を防ぎ、Test Acc 85.70%を達成。

---

### 3つの原因まとめ

| 原因 | Phase 1 | Phase 2 | 対策 |
|------|---------|---------|------|
| **データ量** | 1000件（少ない） | 5000件（5倍） | データを増やす |
| **モデル複雑度** | 66M parameters | 66M parameters | （変更なし） |
| **学習回数** | Early Stopping | Early Stopping（patience=2） | Early Stopping |

**最も効果的だった対策**：
- **データ量を5倍に増やす**（1000件 → 5000件）
- Test精度 +6.37%の劇的改善

---

## 過学習の見分け方

### Train-Val-Test精度のパターン

#### ✅ 正常（Phase 2）

```
Train: 95.64%  ┐
Val:   86.36%  ├─ 約10%差（許容範囲）
Test:  85.70%  ┘    0.66%差（ほぼ同じ！）
```

**特徴**：
- Train が少し高い（正常）
- **Val と Test がほぼ同じ** ← 重要！
- Val-Test Gap 0.66%（小さい）

**評価**: 汎化性能が高い ✅

---

#### ⚠️ 軽度の過学習（Phase 1）

```
Train: 98.43%  ┐
Val:   86.67%  │ 約12%差（やや大きい）
Test:  79.33%  ┘    7.34%差（大きい！）
```

**特徴**：
- Train が高すぎる（暗記の兆候）
- **Val-Test Gap が大きい** ← 問題！
- Val-Test Gap 7.34%（過学習の証拠）

**評価**: 汎化性能が低い ⚠️

---

#### ❌ 重度の過学習

```
Train: 99.99%  ┐
Val:   75.00%  │ 約25%差（異常）
Test:  70.00%  ┘    5%差（Val-Test Gap）
```

**特徴**：
- Train がほぼ100%（完全に暗記）
- Val/Test が低い（実用性なし）
- Train-Val Gap が巨大（25%）

**評価**: 完全に過学習、使い物にならない ❌

---

### チェックリスト

| 項目 | 正常 | 過学習 |
|------|------|--------|
| Train精度 | 90-95% | 98-100% |
| Train-Val Gap | <10% | >15% |
| **Val-Test Gap** | **<2%** | **>5%** |
| Test精度 | 目標達成 | 目標未達 |

**最重要指標**: **Val-Test Gap**
- 小さい（<2%）→ 汎化性能が高い ✅
- 大きい（>5%）→ 過学習している ❌

---

## 過学習を防ぐ方法

### Issue #6で実施した対策

#### 1. データ量を増やす（最も効果的）

```python
# Phase 1: 1000件 → Test Acc 79.33% ❌
# Phase 2: 5000件 → Test Acc 85.70% ✅

# データ量 5倍 → Test精度 +6.37%改善
```

**なぜ効果的か**：
- モデルが「暗記」できなくなる
- 多様なパターンを学習せざるを得ない
- 汎化性能が向上

**一般的な目安**：
- パラメータ数 > データ数 → 過学習しやすい
- パラメータ数 < データ数 → 過学習しにくい
- DistilBERT（66M params）なら数万件以上が理想

---

#### 2. Early Stopping（学習の早期終了）

```python
def train_model(model, train_loader, val_loader, patience=2):
    """
    Val精度が改善しなくなったら学習を停止
    """
    best_val_accuracy = 0.0
    patience_counter = 0

    for epoch in range(max_epochs):
        # 学習...
        val_accuracy = evaluate(model, val_loader)

        if val_accuracy > best_val_accuracy:
            # 改善 → モデル保存
            best_val_accuracy = val_accuracy
            patience_counter = 0
            save_model(model)
        else:
            # 改善なし → カウント
            patience_counter += 1
            if patience_counter >= patience:
                print("Early stopping!")
                break

    # ベストモデルを復元
    load_best_model(model)
    return model
```

**効果**：
- 過学習する前に学習を停止
- ベストなタイミングのモデルを採用
- Phase 2: Epoch 3で停止（Epoch 5で過学習防止）

---

#### 3. Train/Val/Test分割（適切な評価）

```python
# Train 70%: パターンを学習
# Val   15%: 過学習を検出（Early Stoppingで使用）
# Test  15%: 最終評価（モデル選択に使わない）
```

**重要**：
- **Testデータは学習に一切使わない**
- Valで過学習を検出、Testで最終評価
- これにより「本当の性能」を測定できる

詳細: [Train/Val/Test Split](Train-Val-Test-Split)

---

### その他の対策（今回は未実施）

#### 4. Dropout（モデル内部で一部を無効化）

```python
# ランダムにニューロンを無効化して「暗記」を防ぐ
model = DistilBertForSequenceClassification.from_pretrained(
    'distilbert-base-uncased',
    num_labels=2,
    dropout=0.3  # 30%のニューロンを無効化
)
```

**効果**：
- モデルが「特定の経路」に依存しなくなる
- 暗記を防ぐ
- 汎化性能が向上

---

#### 5. Data Augmentation（データ拡張）

```python
# レビューを少し変えて「似たデータ」を作る
original = "Great game! Love it!"

augmented = [
    "Great game! I love it!",     # 単語追加
    "Awesome game! Love it!",     # 単語置換（Great → Awesome）
    "Love it! Great game!",       # 順序入れ替え
    "Great game! Really love it!", # 単語追加
]
```

**効果**：
- データ量を疑似的に増やす
- モデルが「表現の多様性」を学習
- 過学習を防ぐ

---

#### 6. Regularization（正則化）

```python
# パラメータが大きくなりすぎないように制約
optimizer = AdamW(
    model.parameters(),
    lr=2e-5,
    weight_decay=0.01  # L2正則化
)
```

**効果**：
- パラメータの値を抑制
- モデルが「シンプルなパターン」を学習
- 過学習を防ぐ

---

#### 7. モデルのサイズを小さくする

```python
# DistilBERT（66M） → さらに小さいモデル
model = TinyBertForSequenceClassification.from_pretrained(
    'huawei-noah/TinyBERT_General_4L_312D'  # 14M parameters
)
```

**効果**：
- パラメータ数が減る → 暗記しにくい
- ただし、表現力も下がる（トレードオフ）

---

### 対策の優先順位

| 順位 | 対策 | 効果 | 実装難易度 | Issue #6 |
|------|------|------|------------|----------|
| 1 | **データ量を増やす** | ★★★★★ | 中 | ✅ 実施 |
| 2 | **Early Stopping** | ★★★★☆ | 低 | ✅ 実施 |
| 3 | **Train/Val/Test分割** | ★★★★☆ | 低 | ✅ 実施 |
| 4 | Dropout | ★★★☆☆ | 低 | 未実施 |
| 5 | Data Augmentation | ★★★☆☆ | 中 | 未実施 |
| 6 | Regularization | ★★☆☆☆ | 低 | 未実施 |
| 7 | モデル縮小 | ★★☆☆☆ | 低 | 未実施 |

**Issue #6の成功要因**：
- 上位3つの対策を実施
- 特に「データ量5倍」が劇的な改善をもたらした

---

## まとめ

### 重要ポイント

| 項目 | 説明 |
|------|------|
| **過学習とは** | 学習データを「暗記」して、新しいデータに対応できない状態 |
| **なぜ悪いのか** | 本番（新しいデータ）で性能が出ない = 実用性がない |
| **なぜ起きるのか** | ①データ量不足 ②モデルが複雑 ③学習しすぎ |
| **見分け方** | Train精度が高すぎる、**Val-Test Gapが大きい** |
| **防ぐ方法** | ①**データを増やす** ②Early Stopping ③適切な分割 |

---

### Issue #6での実践

| 指標 | Phase 1（過学習） | Phase 2（正常） | 改善 |
|------|-------------------|-----------------|------|
| Dataset | 1000件 | 5000件 | 5倍 |
| Train Acc | 98.43% | 95.64% | -2.79% |
| Val Acc | 86.67% | 86.36% | -0.31% |
| **Test Acc** | **79.33%** | **85.70%** | **+6.37%** ✅ |
| **Val-Test Gap** | **7.34%** | **0.66%** | **-6.68%** ✅ |

**結論**：
- Phase 1で過学習を検出（Val-Test Gap 7.34%）
- Phase 2でデータ量5倍 → 過学習解消
- Test精度が目標達成（85.70% ≥ 85%）

**教訓**：
- **データ量が最も重要**（5倍で+6.37%改善）
- **Val-Test Gapが過学習の指標**（7.34% → 0.66%）
- **Train精度100%は危険信号**（95.64%が健全）

---

### グラフで見るPhase 1 → Phase 2の改善

```
精度
100% ┤
     │     Phase 1: Train 98.43%（暗記）
 95% ┤   ╱─────────
     │  ╱       Phase 2: Train 95.64%（健全）
 90% ┤ ╱
     │╱
 85% ┼────────────────── Phase 2: Test 85.70% ✅
     │    Phase 1&2: Val ~86%
 80% ┤
     │         Phase 1: Test 79.33% ❌
 75% ┤
     │
     └─────────────────────────────────
     0    1000   2000   3000   4000   5000
              データ量（件）
```

**Phase 1 → Phase 2の変化**：
- Train精度が下がった（98% → 95%）← **良いこと！**
- Test精度が上がった（79% → 85%）← **目標達成！**
- Val-Test Gapが縮小（7% → 0.7%）← **汎化性能向上！**

---

### 機械学習の本質

> **「学習データの精度100%は目標ではない」**
>
> **「新しいデータに対する予測精度こそが価値」**

過学習を理解し防ぐことは、**実用的な機械学習モデル**を作る上で最も重要なスキルの一つです。

---

## 参考リンク

- **[Issue #6](https://github.com/rindguitar/game-demand-forecast/issues/6)**: PyTorch感情分析モデルをゼロから学習
  - Phase 1: 過学習検出（Val-Test Gap 7.34%）
  - Phase 2: データ量5倍で過学習解消、目標達成
- **[汎化性能（Generalization）](Generalization)**: 過学習の表裏一体の概念（未知データへの対応力）
- **[Train/Val/Test Split](Train-Val-Test-Split)**: データセット分割の基礎知識
- **[NaN（欠損データ）](NaN-Missing-Data)**: データ品質の重要性

---

**更新履歴**:
- 2026-04-14: 初版作成（Issue #6完了時）
