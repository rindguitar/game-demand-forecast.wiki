# 推論パイプライン（Inference Pipeline）

## 概要

**推論パイプライン（Inference Pipeline）** とは、学習済みモデルを使って新しいデータに対して予測を行う一連の処理フローのこと。

機械学習モデルを「学習する」コードと「使う」コードは別物であり、推論パイプラインは後者を指す。

## 学習コード vs 推論パイプライン

### 学習コード（Training Code）

```python
# scripts/train_sentiment.py
# 目的: モデルを学習してmodel.pthを作成

# - データセット読み込み
# - DataLoader作成
# - 学習ループ（Epoch, Batch）
# - Loss計算・Backpropagation
# - Validation
# - Early Stopping
# - モデル保存
```

**特徴:**
- 複雑で長い（数百行）
- データセット全体を扱う
- GPU/CPU、バッチサイズ、学習率などの設定が必要
- 一度だけ実行される

### 推論パイプライン（Inference Pipeline）

```python
# src/nlp/inference.py
# 目的: 学習済みモデルで新しいテキストを予測

from src.nlp.inference import predict_sentiment

# 1行で予測完了
result = predict_sentiment("This game is amazing!")
# → {'label': 'POSITIVE', 'score': 0.95}
```

**特徴:**
- シンプルで短い
- 単一データでも使える
- 設定不要（自動で最適化）
- 何度も実行される

## 推論パイプラインの構成要素

### 1. モデル読み込み

```python
# 学習済みモデルファイル（.pth）を読み込む
model = SentimentClassifier()
model.load_state_dict(torch.load('models/best_model/model.pth'))
model.eval()  # 推論モードに切り替え
```

### 2. トークナイザー読み込み

```python
# テキストをモデルが理解できる形式に変換するツール
tokenizer = AutoTokenizer.from_pretrained('models/best_model')
```

### 3. 前処理

```python
# テキストを数値ベクトルに変換
inputs = tokenizer(
    text,
    padding=True,           # パディング
    truncation=True,        # 長すぎる文を切る
    max_length=128,         # 最大長
    return_tensors='pt'     # PyTorchテンソルで返す
)
```

### 4. 予測実行

```python
# モデルに入力して予測
with torch.no_grad():  # 学習しない（勾配計算不要）
    logits = model(inputs['input_ids'], inputs['attention_mask'])
    probs = torch.softmax(logits, dim=1)  # 確率に変換
    pred = torch.argmax(probs, dim=1)     # 最大確率のラベル
```

### 5. 後処理

```python
# 結果を人間が読める形式に変換
return {
    'label': 'POSITIVE' if pred == 1 else 'NEGATIVE',
    'score': probs[0][pred].item()
}
```

## 実装例

### 基本的な推論パイプライン

```python
# src/nlp/inference.py

import torch
from transformers import AutoTokenizer
from src.nlp.model import SentimentClassifier

class SentimentPredictor:
    """感情分析の推論パイプライン"""

    def __init__(self, model_path='models/best_model'):
        """
        モデルとトークナイザーを読み込み

        Args:
            model_path: 学習済みモデルのディレクトリパス
        """
        self.device = 'cuda' if torch.cuda.is_available() else 'cpu'

        # トークナイザー読み込み
        self.tokenizer = AutoTokenizer.from_pretrained(model_path)

        # モデル読み込み
        self.model = SentimentClassifier(n_classes=2)
        self.model.load_state_dict(
            torch.load(f'{model_path}/model.pth', map_location=self.device)
        )
        self.model.to(self.device)
        self.model.eval()  # 推論モードに切り替え

    def predict(self, text: str) -> dict:
        """
        単一テキストの感情予測

        Args:
            text: 予測するテキスト

        Returns:
            {'label': 'POSITIVE' or 'NEGATIVE', 'score': 確率}
        """
        # 前処理
        inputs = self.tokenizer(
            text,
            padding=True,
            truncation=True,
            max_length=128,
            return_tensors='pt'
        )
        inputs = {k: v.to(self.device) for k, v in inputs.items()}

        # 推論
        with torch.no_grad():
            logits = self.model(inputs['input_ids'], inputs['attention_mask'])
            probs = torch.softmax(logits, dim=1)
            pred = torch.argmax(probs, dim=1).item()
            score = probs[0][pred].item()

        # 結果フォーマット
        return {
            'label': 'POSITIVE' if pred == 1 else 'NEGATIVE',
            'score': score
        }

    def predict_batch(self, texts: list) -> list:
        """
        複数テキストの感情予測（バッチ処理）

        Args:
            texts: 予測するテキストのリスト

        Returns:
            結果のリスト
        """
        # 前処理
        inputs = self.tokenizer(
            texts,
            padding=True,
            truncation=True,
            max_length=128,
            return_tensors='pt'
        )
        inputs = {k: v.to(self.device) for k, v in inputs.items()}

        # 推論
        with torch.no_grad():
            logits = self.model(inputs['input_ids'], inputs['attention_mask'])
            probs = torch.softmax(logits, dim=1)
            preds = torch.argmax(probs, dim=1)

        # 結果フォーマット
        results = []
        for i, pred in enumerate(preds):
            results.append({
                'label': 'POSITIVE' if pred == 1 else 'NEGATIVE',
                'score': probs[i][pred].item()
            })

        return results

# 使い方
if __name__ == '__main__':
    predictor = SentimentPredictor('models/best_model')

    # 単一テキスト
    result = predictor.predict("This game is amazing!")
    print(result)  # {'label': 'POSITIVE', 'score': 0.95}

    # 複数テキスト
    texts = ["Great game!", "Terrible experience", "Not bad"]
    results = predictor.predict_batch(texts)
    for text, result in zip(texts, results):
        print(f"{text} → {result['label']} ({result['score']:.2%})")
```

### 簡易版（関数スタイル）

```python
# src/nlp/inference.py（シンプル版）

def predict_sentiment(text: str, model_path='models/best_model') -> dict:
    """
    感情分析の簡易推論関数

    Args:
        text: 予測するテキスト
        model_path: モデルパス

    Returns:
        {'label': 'POSITIVE' or 'NEGATIVE', 'score': 確率}
    """
    # グローバル変数でモデルをキャッシュ（初回のみ読み込み）
    global _predictor
    if '_predictor' not in globals():
        _predictor = SentimentPredictor(model_path)

    return _predictor.predict(text)

# 使い方
result = predict_sentiment("This game is amazing!")
```

## なぜ推論パイプラインが必要か？

### 学習コードをそのまま使うと...

```python
# ❌ 悪い例: 学習スクリプトを直接使う

# 1. 複雑な設定が必要
train_df, val_df, test_df = load_datasets(...)
tokenizer = AutoTokenizer.from_pretrained(...)
loader = create_dataloaders(...)

# 2. バッチ処理前提
for batch in loader:
    # 単一テキストを予測したいだけなのに...

# 3. 学習コードが混在
optimizer = AdamW(...)
loss = criterion(...)  # 予測だけなのに不要

# 4. 再利用困難
# 他のスクリプトから呼び出せない
```

### 推論パイプラインを使うと...

```python
# ✅ 良い例: 推論パイプライン

from src.nlp.inference import predict_sentiment

# シンプル！
result = predict_sentiment("This game is amazing!")
```

## 実際のユースケース

### 1. 新しいレビューの分析

```python
# Steam APIから新しいレビューを取得
new_reviews = fetch_new_reviews_from_steam(app_id=730)

# 推論パイプラインで分析
for review in new_reviews:
    result = predict_sentiment(review['text'])
    print(f"{review['author']}: {result['label']}")
```

### 2. リアルタイム分析

```python
# Webアプリケーション
@app.route('/analyze', methods=['POST'])
def analyze():
    text = request.json['text']
    result = predict_sentiment(text)
    return jsonify(result)
```

### 3. バッチ処理

```python
# 大量のレビューを一括分析
df = pd.read_csv('new_reviews.csv')
results = predictor.predict_batch(df['review_text'].tolist())
df['sentiment'] = [r['label'] for r in results]
df['confidence'] = [r['score'] for r in results]
```

## 推論パイプラインの最適化

### 1. モデルのキャッシュ

```python
# グローバル変数でモデルを保持（初回のみ読み込み）
_predictor = None

def get_predictor():
    global _predictor
    if _predictor is None:
        _predictor = SentimentPredictor()
    return _predictor
```

### 2. バッチサイズの調整

```python
# GPU使用時はバッチサイズを大きく
predictor.predict_batch(texts, batch_size=32)

# CPU使用時は小さく
predictor.predict_batch(texts, batch_size=8)
```

### 3. 量子化（Quantization）

```python
# モデルサイズを削減（速度向上）
model = torch.quantization.quantize_dynamic(
    model, {torch.nn.Linear}, dtype=torch.qint8
)
```

## まとめ

| 項目 | 学習コード | 推論パイプライン |
|-----|----------|---------------|
| **目的** | モデルを作る | モデルを使う |
| **複雑さ** | 複雑（数百行） | シンプル（数十行） |
| **実行頻度** | 1回 | 何度も |
| **入力** | データセット全体 | 単一/複数テキスト |
| **出力** | モデルファイル | 予測結果 |
| **再利用性** | 低い | 高い |

推論パイプラインを実装することで、学習済みモデルを**誰でも簡単に**使えるようになります。

## 関連ページ

- [Learning Curve実験結果（Issue #11）](https://github.com/rindguitar/game-demand-forecast/issues/11)
- [[Random Seed選択ガイド|Random-Seed-Selection]]
- [[感情分析モデル検証|Sentiment-Analysis-Validation]]
