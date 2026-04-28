# Train/Val/Test分割の基礎知識

機械学習における**Train（学習用）/Validation（検証用）/Test（テスト用）**データセット分割の役割と必要性を解説します。

---

## 📚 目次

1. [概要](#概要)
2. [それぞれの役割](#それぞれの役割)
3. [なぜ3分割が必要か？](#なぜ3分割が必要か)
4. [失敗例から学ぶ](#失敗例から学ぶ)
5. [正しい使い方](#正しい使い方)
6. [分割比率の根拠](#分割比率の根拠)
7. [まとめ](#まとめ)

---

## 概要

### データセット分割の全体像

```
データセット全体（1000件）
├── Train（700件・70%）   ← モデルに「学習させる」データ
├── Val（150件・15%）     ← 学習中に「調整する」ためのデータ
└── Test（150件・15%）    ← 最後に「本当の実力を測る」データ
```

### 基本ルール

| データセット | 役割 | 学校の例え | 使用回数 |
|------------|------|----------|---------|
| **Train** | 学習 | 授業・教科書 | 何度も |
| **Val** | 検証 | 模擬試験 | 学習中に何度も |
| **Test** | 最終評価 | 本番試験 | **1回のみ** |

---

## それぞれの役割

### 1. **Train（学習用）** - モデルの「教科書」

#### 役割
- モデルがこのデータから**パターンを学習**する
- 「"great game" → Positive」「"terrible" → Negative」などを覚える

#### 学校の例え
- **授業**・**教科書**
- 数学の問題を何度も解いて解き方を覚える

#### 実際の処理
```python
# Trainデータでモデルを学習
for epoch in range(5):
    for batch in train_loader:
        # 正解ラベルとの差（loss）を計算
        loss = criterion(model(batch), labels)

        # 間違いを修正（パラメータ更新）
        optimizer.zero_grad()
        loss.backward()
        optimizer.step()
```

#### 重要な点
- ✅ **パラメータ更新はTrainのみ**で行う
- ✅ 多いほど学習が安定（パターンをよく学べる）
- ❌ Trainでしか使わないと過学習のリスク

---

### 2. **Val（検証用）** - モデルの「模擬試験」

#### 役割
- **学習中に**、モデルの実力を測る
- 学習がうまくいっているか確認
- **Early Stopping**や**ハイパーパラメータ調整**に使用

#### なぜ必要？ - 過学習（Overfitting）を検出するため

```
悪い例（過学習）:
Epoch 1: Train Loss 0.5, Val Acc 80%
Epoch 2: Train Loss 0.3, Val Acc 85%
Epoch 3: Train Loss 0.1, Val Acc 83% ← Val下がった！
Epoch 4: Train Loss 0.05, Val Acc 80% ← さらに下がった！

→ Trainデータを「暗記」してしまい、新しいデータに対応できない
```

#### Early Stoppingの仕組み

```python
best_val_accuracy = 0.0
patience_counter = 0
patience = 2

for epoch in range(epochs):
    # Train
    train_loss = train_epoch(model, train_loader)

    # Val評価
    val_predictions, val_labels = evaluate(model, val_loader)
    val_accuracy = accuracy(val_predictions, val_labels)

    # Early Stopping判定
    if val_accuracy > best_val_accuracy:
        best_val_accuracy = val_accuracy
        patience_counter = 0
        save_model(model)  # ベストモデルを保存
        print(f"✅ New best model! Val Acc: {val_accuracy:.2%}")
    else:
        patience_counter += 1
        print(f"⚠️ No improvement ({patience_counter}/{patience})")

        if patience_counter >= patience:
            print("🛑 Early stopping triggered!")
            break  # 学習終了
```

#### 学校の例え
- **模擬試験**
- 本番試験（Test）の前に、実力を確認する
- 模擬試験の結果を見て勉強方法を調整

#### 重要な点
- ✅ **パラメータ更新には使わない**（推論のみ）
- ✅ 学習中に何度も評価して調整
- ✅ 過学習を検出できる

#### 🎯 Best Model保存の基準はVal Accuracy

**重要**: 学習中に最高性能のモデルを保存する際は、**Val Accuracyを基準にする**のが正しい実装です。

```python
# 正しい実装
if val_accuracy > best_val_accuracy:
    best_val_accuracy = val_accuracy
    best_epoch = epoch + 1
    torch.save(model.state_dict(), model_save_path)  # ← Val基準で保存
    print(f"✅ New best model saved! (Val Acc: {val_accuracy:.2%})")
```

**Test Accuracyで保存してはいけない理由**:

1. **Test set contamination（テストセット汚染）のリスク**
   ```
   もしTest Accuracyで保存すると:
   Epoch 1: Val 84.5%  Test 83.2%
   Epoch 2: Val 85.2%  Test 84.1%
   Epoch 3: Val 85.8%  Test 86.0%
   Epoch 4: Val 85.1%  Test 87.2%  ← Test高いので保存
   Epoch 5: Val 84.9%  Test 88.0%  ← Test高いので保存

   → Testデータに最適化されてしまう
   → 新しい未知データでは性能が落ちる可能性
   ```

2. **機械学習の鉄則**
   > **"Never touch the test set until final evaluation"**
   > （最終評価まで、Testセットに触れるな）

   - Test setは「モデル選択」に使うべきではない
   - Test setは「最終評価」のみに使用

3. **正しいワークフロー**
   ```
   Val Accuracyでモデル選択
     ↓
   Best modelを保存
     ↓
   学習完了後、Test setで1回だけ最終評価
     ↓
   Test Accuracyが真の性能指標
   ```

**Testデータの正しい使い方**:
- ✅ 学習ログで各エポックのTest精度を**記録**（学習の安定性確認）
- ✅ 全エポックのTest平均精度を**表示**（安定性の指標）
- ❌ Test精度で**モデル選択**はしない

**実装例**:
```python
# train_model()の実装
for epoch in range(epochs):
    # Train
    train_loss = train_epoch(model, train_loader, optimizer, device)

    # Val評価（モデル選択用）
    val_accuracy = evaluate(model, val_loader, device)

    # Test評価（ログ記録のみ、モデル選択には使わない）
    test_accuracy = evaluate(model, test_loader, device)
    print(f"Test Accuracy: {test_accuracy:.2%}")  # ← ログ表示のみ

    # Best model保存（Val基準）
    if val_accuracy > best_val_accuracy:
        save_model(model)  # ← Val基準で保存（正しい）
```

**まとめ**:
- **モデル保存基準**: Val Accuracy（過学習防止）
- **最終評価**: Test Accuracy（真の性能）
- **ログ記録**: Test平均Accuracy（学習の安定性確認）

---

### 3. **Test（テスト用）** - モデルの「本番試験」

#### 役割
- **学習が完全に終わった後**に、1回だけ使用
- モデルの**真の実力**を測定
- **絶対に学習に使ってはいけない**

#### なぜ必要？ - Valデータも間接的に学習に影響を与えているため

```
問題例:
1. Val Accが高いハイパーパラメータを選択
   → learning_rate=2e-5 は Val Acc 85%
   → learning_rate=1e-5 は Val Acc 80%
   → 2e-5を採用！

2. Val Accが高いエポックでEarly Stopping
   → Epoch 3で Val Acc 最高 → そこで停止

3. Val Accが高いモデル構造を採用
   → Dropout=0.3 は Val Acc 85%
   → Dropout=0.5 は Val Acc 82%
   → 0.3を採用！

→ Valデータに「最適化」されてしまう（間接的な過学習）
→ 本当の実力はTestで測る必要がある
```

#### 正しい使い方

```python
# 学習完了後、1回だけTestで評価
model.load_state_dict(torch.load('best_model.pth'))  # ベストモデル読み込み

# Testデータで最終評価（1回のみ）
test_predictions, test_labels = evaluate(model, test_loader)
test_accuracy = accuracy(test_predictions, test_labels)

print(f"Test Accuracy: {test_accuracy:.2%}")  # これが真の実力
```

#### 学校の例え
- **本番試験**
- 1回しか受けられない
- 模擬試験の成績が良くても、本番で失敗することがある

#### 重要な点
- ✅ **学習完了後、1回のみ使用**
- ❌ **絶対に学習・調整に使わない**
- ✅ これが真の性能指標

---

## なぜ3分割が必要か？

### 🎯 目的: 未知のデータでも使えるモデルを作る

機械学習の最終目標は、**学習に使っていないデータでも正しく予測できる**こと。

#### 悪い例: 過学習（Overfitting）

```
モデル: 「"great game"はPositive、"terrible"はNegative」

学習データを暗記:
- "great game!" → Positive ✅
- "terrible game" → Negative ✅

新しいデータで失敗:
- "awesome game!" → Negative ❌（"great"しか覚えていない）
- "awful game" → Positive ❌（"terrible"しか覚えていない）
```

#### 3分割で防ぐ仕組み

```
Train: パターンを学習
  ↓
Val: 学習中に「新しいデータでも使えるか？」確認
  ↓ 過学習を検出したらEarly Stopping
  ↓
Test: 本当に新しいデータで使えるか最終確認
```

---

## 失敗例から学ぶ

### ❌ **失敗例1: Train/Testのみ（Valなし）**

```python
# 悪い例
train_df, test_df = train_test_split(df, test_size=0.2)

for epoch in range(100):  # いつ止める？
    train_epoch(model, train_loader)

# 問題点
# - 過学習を検出できない
# - Early Stoppingできない
# - いつ学習を止めるべきか分からない
```

**結果**:
```
Train Acc 99%, Test Acc 60% ← 暗記しただけ
```

---

### ❌ **失敗例2: Trainのみ（Val/Testなし）**

```python
# 悪い例
# Trainだけで学習・評価

train_acc = evaluate(model, train_loader)
print(f"Train Accuracy: {train_acc:.2%}")  # 95%！

# 問題点
# - モデルの実力が分からない
# - 新しいデータで使えるか不明
```

**結果**:
```
「学習成功！95%の精度！」と思ったら、
実際の新データ: 50%（ランダムと同じ）
```

---

### ❌ **失敗例3: TestをValとして使う**

```python
# 悪い例
for epoch in range(10):
    train_epoch(model, train_loader)

    # TestをValの代わりに使う（ダメ！）
    test_acc = evaluate(model, test_loader)

    if test_acc > best_acc:
        save_model()  # Testに最適化されてしまう

# 問題点
# - Testデータで何度も評価
# - Testデータに最適化されてしまう
```

**結果**:
```
Test Acc 90%（嘘）← Testデータに過学習しただけ
実際の新データ: 70%
```

---

## 正しい使い方

### ✅ Issue #6の実装例

```python
from src.data.dataset_split import split_train_val_test
from src.nlp.train import train_model
from src.nlp.evaluation import evaluate_sentiment_model

# 1. データセット分割（70:15:15）
df = pd.read_csv('data/train/reviews_1000.csv')
train_df, val_df, test_df = split_train_val_test(df)

# 2. DataLoader作成
train_loader, val_loader, test_loader = create_dataloaders(
    train_df, val_df, test_df, tokenizer, batch_size=32
)

# 3. モデル学習（TrainとValのみ使用）
model = SentimentClassifier()
model.to('cuda')

trained_model = train_model(
    model,
    train_loader,  # ← 学習に使用
    val_loader,    # ← Early Stoppingに使用
    epochs=5,
    patience=2
)

# 4. 最終評価（Testを1回のみ使用）
test_predictions, test_labels = evaluate(trained_model, test_loader)
results = evaluate_sentiment_model(test_labels, test_predictions)

print(f"Test Accuracy: {results['accuracy']:.2%}")  # これが真の実力
```

### フロー図

```
┌─────────────┐
│ 全データ    │ 1000件
│ (1000件)    │
└──────┬──────┘
       │ split_train_val_test()
       │
   ┌───┴───┬────────┬────────┐
   │       │        │        │
   ▼       ▼        ▼        ▼
Train    Val      Test
700件    150件    150件
   │       │        │
   │       │        │
   ▼       ▼        │
学習    Early      │
ループ   Stopping   │
   │       │        │
   └───┬───┘        │
       │            │
       ▼            │
  ベストmodel       │
       │            │
       └────────────┤
                    │
                    ▼
               最終評価
            （1回のみ）
```

---

## 分割比率の根拠

### 標準的な比率: 70:15:15

| データセット | 比率 | 件数 | 根拠 |
|------------|------|------|------|
| Train | 70% | 700件 | 学習に十分なデータ量 |
| Val | 15% | 150件 | Early Stopping判定に十分 |
| Test | 15% | 150件 | 最終評価に十分 |

### なぜこの比率？

#### Train 70%
- **多いほど学習が安定**（パターンをよく学べる）
- 少ないと学習不足（underfitting）
- 多すぎるとVal/Testが少なくなり、評価が不安定

#### Val 15%
- **Early Stopping判定に十分なサンプル数**
- 少ないと判定が不安定（ノイズに左右される）
- 多すぎるとTrainが減り、学習不足

#### Test 15%
- **最終評価に十分なサンプル数**
- 少ないと信頼性が低い（例: 10件で90%でも意味がない）
- 多すぎるとTrainが減り、学習不足

---

### データ量別の推奨比率

| データ量 | 推奨比率 | 例 |
|---------|---------|-----|
| 小規模（<1000件） | 70:15:15 | Issue #6（1000件） |
| 中規模（1000-10000件） | 80:10:10 | 5000件 → 4000/500/500 |
| 大規模（>10000件） | 90:5:5 | 100000件 → 90000/5000/5000 |
| 超大規模（>100000件） | 98:1:1 | 1000000件 → 980000/10000/10000 |

**理由**: データが多いほど、少ない比率でも絶対数が十分になる

---

### 実装での分割方法

```python
from sklearn.model_selection import train_test_split

def split_train_val_test(df, train_ratio=0.7, val_ratio=0.15, test_ratio=0.15):
    """
    データセットをTrain/Val/Testに分割

    重要: stratify指定でラベルバランスを維持
    """
    # Train+Val / Test に分割
    train_val_df, test_df = train_test_split(
        df,
        test_size=test_ratio,
        stratify=df['label'],  # ← ラベルバランス維持
        random_state=42
    )

    # Train / Val に分割
    val_ratio_adjusted = val_ratio / (train_ratio + val_ratio)
    train_df, val_df = train_test_split(
        train_val_df,
        test_size=val_ratio_adjusted,
        stratify=train_val_df['label'],  # ← ラベルバランス維持
        random_state=42
    )

    return train_df, val_df, test_df
```

#### stratify指定の重要性

```
stratify指定なし（悪い例）:
Train: 400 Pos / 300 Neg (57% Pos)
Val:   50 Pos / 100 Neg (33% Pos)
Test:  50 Pos / 100 Neg (33% Pos)
→ バランスがバラバラ！

stratify指定あり（良い例）:
Train: 350 Pos / 350 Neg (50% Pos) ✅
Val:   75 Pos / 75 Neg (50% Pos) ✅
Test:  75 Pos / 75 Neg (50% Pos) ✅
→ 全てバランス維持！
```

---

## まとめ

### 重要なルール

1. ✅ **Trainでのみ学習**（パラメータ更新）
2. ✅ **Valで調整**（Early Stopping、ハイパーパラメータ）
3. ✅ **Testは1回のみ**（最終評価）
4. ❌ **絶対にTestで学習・調整しない**

### 学校の試験で例えると

| データセット | 学校の例え | やること | 頻度 |
|------------|----------|---------|------|
| Train | 授業・教科書 | 問題を解いて学ぶ | 何度も |
| Val | 模擬試験 | 実力確認・勉強方法調整 | 何度も |
| Test | 本番試験 | 真の実力測定 | **1回のみ** |

### チェックリスト

- [ ] データセットを70:15:15（またはデータ量に応じた比率）で分割
- [ ] stratify指定でラベルバランスを維持
- [ ] Trainでのみパラメータ更新
- [ ] Valで過学習を検出（Early Stopping）
- [ ] Testは学習完了後、1回のみ使用
- [ ] Test結果を最終的な性能指標とする

---

## 参考資料

- [Issue #6: PyTorchで感情分析モデルをゼロから学習](https://github.com/rindguitar/game-demand-forecast/issues/6)
- [dataset_split.py実装](https://github.com/rindguitar/game-demand-forecast/blob/feature/distilbert-finetuning/src/data/dataset_split.py)
- [train.py実装（Early Stopping）](https://github.com/rindguitar/game-demand-forecast/blob/feature/distilbert-finetuning/src/nlp/train.py)

---

🤖 Generated with [Claude Code](https://claude.com/claude-code)
