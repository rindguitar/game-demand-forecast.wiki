# DistilBERT

Hugging Face によって2019年に公開された軽量版BERTモデル。  
本プロジェクトの感情分析モデル（`src/nlp/model.py`）のベースとして使用。

---

## 概要

BERT (Bidirectional Encoder Representations from Transformers) を **知識蒸留 (Knowledge Distillation)** という手法で圧縮した派生モデル。

| 項目 | BERT-base | DistilBERT |
|---|---|---|
| パラメータ数 | 110M | **66M** (40%削減) |
| レイヤー数 | 12 | **6** (半分) |
| 推論速度 | 1.0x | **約1.6倍速い** |
| 精度 | 100% | **約97%** (微減) |

→ 「精度をほぼ維持したまま、軽くて速い」モデル。

---

## 知識蒸留（Knowledge Distillation）

「**教師モデル（BERT）の出力を、生徒モデル（DistilBERT）に真似させる**」学習方法。

```
教師: BERT-base（重い・賢い）
   ↓ 学習中、教師の出力分布を「答え」として渡す
生徒: DistilBERT（軽い・賢く育つ）
```

正解ラベルだけでなく、教師モデルが出した**確率分布全体**を学習することで、教師の「考え方」まで継承できる。

---

## アーキテクチャ

DistilBERT は BERT の Transformer ブロックを **半分（12→6層）** にし、`token_type_embeddings` と pooler 層を削除して構造を簡略化。

```
入力テキスト
   ↓
[WordPiece Tokenizer] ← トークン化（後述）
   ↓
[Embedding Layer]    ← トークンID→ベクトル変換
   ↓
[Transformer × 6]   ← 文脈理解（BERTでは×12）
   ↓
[CLS]トークンの出力 ← 文全体の表現
```

本プロジェクトでは、最後の `[CLS]` トークン出力を使って独自の分類層に通している（`src/nlp/model.py` の `SentimentClassifier`）。

---

## WordPiece トークナイザー

DistilBERT が使うトークナイザー。**約30,000語の固定語彙**を持ち、語彙にない単語は**サブワード（部分単語）**に自動分割する。

### `##` 接頭辞の意味

`##` は「**前のトークンの続き**」を示すマーカー。

| 原文 | 分割結果 |
|---|---|
| `playing` | `play`, `##ing` |
| `wonderful` | `wonder`, `##ful` |
| `goated` | `goat`, `##ed` |
| `unrecommendable` | `un`, `##rec`, `##omm`, `##end`, `##able` |
| `csgo` | `cs`, `##go` |

### メリット・デメリット

| メリット | デメリット |
|---|---|
| 未知語でも構成要素から意味を推測可能 | 解釈時に `##w` などが現れて混乱を招く |
| 語彙サイズを抑えられる（30K） | 長い単語が多数のトークンに分割される |
| 多言語対応がしやすい | 単一トークン単位での意味解釈が難しくなる |

### 解釈性分析での対応

[Layer Integrated Gradients](Layer-Integrated-Gradients) でトークン寄与度を可視化する際、`##` で始まる断片は単体では意味が分からないため、集計（[アトリビューション集計指標](Attribution-Score-Aggregation)）から除外している。

---

## 特殊トークン

DistilBERT の入力には以下が必ず付加される：

| トークン | 役割 |
|---|---|
| `[CLS]` | 文頭。Classification用の特別なトークン |
| `[SEP]` | 文の区切り |
| `[PAD]` | バッチ処理時の埋め草（短い文を揃える）|
| `[UNK]` | 未知語（WordPieceでも分割不能な場合）|
| `[MASK]` | 事前学習時の穴埋め用（fine-tuning時は基本使わない）|

---

## 本プロジェクトでの使用方法

```python
from transformers import AutoModel, AutoTokenizer

# 事前学習済みモデルとトークナイザーの読み込み
tokenizer = AutoTokenizer.from_pretrained('distilbert-base-uncased')
bert = AutoModel.from_pretrained('distilbert-base-uncased')

# トークン化
inputs = tokenizer("great game", return_tensors='pt')
# → input_ids: [[101, 2307, 2208, 102]]  ([CLS] great game [SEP])

# 推論
outputs = bert(**inputs)
cls_output = outputs.last_hidden_state[:, 0, :]  # [CLS]の出力（文表現）
```

本プロジェクトでは、これに dropout + 線形分類層を追加して感情分析用に Fine-tuning している。

---

## 採用理由

| 観点 | 理由 |
|---|---|
| GPU メモリ | GTX 1060 6GB でも余裕で動作（BERT-baseだと厳しい）|
| 推論速度 | リアルタイム性が必要ないが、実験回数を増やしやすい |
| 精度 | BERT-base の約97%と十分実用的 |
| 学習資源 | Hugging Face で簡単に取得・Fine-tuning可能 |

→ 個人開発・小〜中規模データセットの感情分析には最適な選択肢。

---

## 制限事項

| 項目 | 内容 |
|---|---|
| 最大トークン長 | 512トークン（DistilBERTもBERTと同じ）|
| 多言語対応 | 標準の `distilbert-base-uncased` は英語のみ。多言語版（`distilbert-base-multilingual-cased`）あり |
| 文脈長 | 長文では切り捨てや分割処理が必要 |
| Mask Language Model | 事前学習時のタスクのため使用可能だが本プロジェクトでは未使用 |

---

## 関連ドキュメント

- **[ハイパーパラメータとモデルパラメータ](Hyperparameters-vs-Model-Parameters)** - 学習率・dropout等のチューニング
- **[Layer Integrated Gradients](Layer-Integrated-Gradients)** - DistilBERTの予測根拠の可視化
- **[ファインチューニングベンチマーク](Finetuning-Benchmark)** - GTX 1060 6GBでのDistilBERT性能評価
