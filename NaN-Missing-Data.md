# NaN（欠損データ）とは

**NaN = "Not a Number"（数値ではない）**

データ分析やプログラミングで、**「値が存在しない」「欠損している」** ことを表す特別な値です。

---

## 📚 目次

1. [NaNの基本概念](#nanの基本概念)
2. [具体例で理解する](#具体例で理解する)
3. [なぜNaNが発生するのか](#なぜnanが発生するのか)
4. [Pythonでの確認方法](#pythonでの確認方法)
5. [なぜ除去する必要があるのか](#なぜ除去する必要があるのか)
6. [除去の影響](#除去の影響)
7. [他の言語での呼び名](#他のプログラミング言語での呼び名)
8. [まとめ](#まとめ)

---

## NaNの基本概念

**NaN (Not a Number)** は、データが欠損していることを示す特別な値です。

| 項目 | 説明 |
|------|------|
| **正式名称** | Not a Number |
| **意味** | 値が存在しない、欠損している |
| **用途** | データの「穴」を表現する |
| **処理** | 通常は除去するか、別の値で埋める |

---

## 具体例で理解する

### Steamレビューデータでの例

```python
# data/train/reviews_5000.csv の一部
app_id,review_text,label
730,"Great game!",1
570,"Awesome gameplay",1
1086940,NaN,1  # ← これがNaN！
413150,"Love this game",1
```

**3行目を見てください**：
- `app_id`: 1086940（✅ 存在する）
- `review_text`: **NaN**（❌ 存在しない！）
- `label`: 1（✅ 存在する）

このレビューは「Positiveラベルは付いているが、肝心のレビュー本文が空っぽ」という状態です。

### 学校の成績表での例

もっと身近な例で考えてみましょう：

```python
# 生徒の成績表
名前,数学,英語,理科
太郎,85,90,78
花子,92,NaN,88  # ← 英語のテストを欠席
次郎,78,82,95
```

花子さんは英語のテストを欠席したため、**英語の点数が存在しません**。これがNaNです。

---

## なぜNaNが発生するのか？

### 1. データ収集時のエラー

**Steam APIの場合**：
```python
# APIから取得したデータ
{
    "app_id": 1086940,
    "review_text": "",  # ← 空文字列 → NaNに変換される
    "label": 1
}
```

### 2. データが削除された

- ユーザーが後からレビューを削除
- Steam側が規約違反で削除
- でもAPIの応答には残っている（本文だけ空）

### 3. 通信エラー

- ネットワークエラーでデータの一部が欠落
- API側のタイムアウト
- レビュー本文だけ取得失敗

### 4. データベースの不整合

- Steam側のDBで何らかの理由で本文が欠損
- データマイグレーション時のエラー

---

## Pythonでの確認方法

### NaNの検出

```python
import pandas as pd

# CSVファイルを読み込み
df = pd.read_csv('data/train/reviews_5000.csv')

# NaNの数を確認
print(df['review_text'].isna().sum())  # 9

# NaNが含まれる行を表示
nan_rows = df[df['review_text'].isna()]
print(nan_rows)
```

**出力例**：
```
      app_id review_text  label
245   730         NaN      1
512   570         NaN      0
891   1086940     NaN      1
1234  413150      NaN      1
...
```

### 全カラムのNaNを確認

```python
# 各カラムのNaN数を確認
print(df.isna().sum())
```

**出力例**：
```
app_id         0
review_text    9
label          0
dtype: int64
```

---

## なぜ除去する必要があるのか？

### 機械学習モデルはNaNを処理できない

DistilBERTモデルは「テキスト」を分析します。しかし：

```python
from transformers import pipeline

model = pipeline("sentiment-analysis")

# ✅ これは処理できる
result = model("Great game!")
print(result)  # [{'label': 'POSITIVE', 'score': 0.9998}]

# ❌ これは処理できない
result = model(NaN)
# ValueError: text input must be of type `str` (single example), `List[str]` (batch or single pretokenized example)
```

### エラーの実例（Issue #6 Phase 2）

```python
# Phase 2学習中に発生したエラー
Traceback (most recent call last):
  File "scripts/train_sentiment.py", line 95, in <module>
    main()
  File "scripts/train_sentiment.py", line 78, in main
    trained_model = train_model(model, train_loader, val_loader, ...)
  File "/app/src/nlp/train.py", line 45, in train_model
    train_loss = train_epoch(model, train_loader, optimizer, device)
  File "/app/src/nlp/train.py", line 28, in train_epoch
    logits = model(input_ids, attention_mask)
ValueError: text input must be of type str (single example)
```

**原因**：`review_text`にNaNが含まれていたため、モデルに入力できなかった。

---

## 除去の影響

### Issue #6 Phase 2での実例

```python
# NaN除去前
df = pd.read_csv('data/train/reviews_5000.csv')
print(len(df))  # 5000件

# NaN除去
df = df.dropna(subset=['review_text'])
print(len(df))  # 4984件
```

| 項目 | 値 |
|------|------|
| **収集目標** | 5000件 |
| **NaN発生** | 9件（0.18%） |
| **実データ** | 4984件（99.82%） |
| **Train/Val/Test** | 3488 / 748 / 748 |

### 影響評価

**✅ 影響はほぼない**：
- たった9件（0.18%）なので統計的に無視できる
- 5000件 → 4984件でも十分なデータ量
- むしろエラーの原因を排除できて健全
- 最終的にTest Accuracy 85.70%を達成（目標85%クリア）

**⚠️ 大量のNaNがある場合**：
- 例: 5000件中500件がNaN（10%）
- この場合は「なぜNaNが多いのか」を調査すべき
- データ収集スクリプトのバグの可能性
- API側の問題の可能性

---

## 他のプログラミング言語での呼び名

「値が存在しない」という概念は、多くの言語で異なる名前を持ちます：

| 言語/環境 | 表現 | 説明 |
|-----------|------|------|
| **Python/Pandas** | `NaN` | Not a Number |
| **Python/NumPy** | `np.nan` | NumPy版のNaN |
| **SQL** | `NULL` | 値が存在しない |
| **JavaScript** | `null` / `undefined` | nullは意図的な空、undefinedは未定義 |
| **R** | `NA` | Not Available |
| **Java** | `null` | 参照が存在しない |
| **Excel** | `#N/A` | Not Available |

### コード例

```python
# Python/Pandas
import pandas as pd
import numpy as np

df = pd.DataFrame({'A': [1, 2, np.nan, 4]})
print(df['A'].isna())  # [False, False, True, False]
```

```sql
-- SQL
SELECT * FROM reviews WHERE review_text IS NULL;
```

```javascript
// JavaScript
let review = null;
if (review === null) {
    console.log("レビューが存在しません");
}
```

---

## まとめ

| 項目 | 説明 |
|------|------|
| **NaN** | "Not a Number"の略、値が存在しないことを示す |
| **発生理由** | APIエラー、削除されたデータ、通信エラー、DB不整合など |
| **なぜ問題か** | 機械学習モデルは文字列を期待するが、NaNは文字列ではない |
| **対処法** | `df.dropna()` で除去、または他の値で埋める（補完） |
| **影響評価** | 少量（<1%）なら無視できる、大量なら原因調査が必要 |

### 重要ポイント

1. **NaNは「データの穴」**
   - レビュー本文という「中身」が抜け落ちている状態

2. **機械学習では使えない**
   - モデルはテキストを期待するが、NaNはテキストではない
   - エラーの原因になるため除去が必要

3. **影響は少量なら無視できる**
   - Issue #6では9件/5000件（0.18%）のみ
   - 最終的に目標精度を達成（Test Acc 85.70%）

4. **大量のNaNは要注意**
   - データ収集スクリプトのバグの可能性
   - データソース側の問題の可能性

---

## 参考リンク

- **Issue #6**: [PyTorch感情分析モデルをゼロから学習](https://github.com/rindguitar/game-demand-forecast/issues/6)
  - Phase 2でNaN除去を実施（5000件 → 4984件）
- **[Train/Val/Test Split](Train-Val-Test-Split)**: データセット分割の基礎知識
- **Pandas公式ドキュメント**: [Working with missing data](https://pandas.pydata.org/docs/user_guide/missing_data.html)

---

**更新履歴**:
- 2026-04-14: 初版作成（Issue #6 Phase 2完了時）
