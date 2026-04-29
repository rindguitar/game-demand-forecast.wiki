# トピック抽出（Topic Extraction）- BERTopic解説

BERTopicを使ったトピック抽出の概念と使い方を解説します。

---

## 📚 目次

1. [トピック抽出とは何か？](#トピック抽出とは何か)
2. [トピックの定義](#トピックの定義)
3. [どうやって区分しているのか？](#どうやって区分しているのか)
4. [用語解説](#用語解説)
5. [キーワード検索との違い](#キーワード検索との違い)
6. [実装例](#実装例)

---

## トピック抽出とは何か？

### 定義

**トピック抽出 = 似たような内容を話しているレビューを自動でグループ化する技術**

大量のレビューから、人間が読まなくても**自動的に「何について話しているか」を発見**できます。

### 例

```
1000件のゲームレビューがある

↓ トピック抽出実行 ↓

Topic 0 (200件): Story - ストーリーについて話しているレビュー
Topic 1 (150件): Bugs - バグ・クラッシュについて話しているレビュー
Topic 2 (120件): Farming - 農業シミュレーションについて話しているレビュー
Topic 3 (100件): Multiplayer - マルチプレイについて話しているレビュー
...
Outlier (100件): どのトピックにも属さないレビュー
```

---

## トピックの定義

### トピックとは？

**トピック = 似たような内容を話しているレビューのグループ**

- **Topic 0**: ストーリーについて話しているレビューのグループ
- **Topic 1**: バグ・クラッシュについて話しているレビューのグループ
- **Topic 2**: ファーミング（農業）について話しているレビューのグループ

### 具体例で理解する

```
レビュー1: "This game has an amazing story and great characters"
レビュー2: "The story is boring and characters are bland"
レビュー3: "Game crashes all the time, unplayable"
レビュー4: "Too many bugs, needs fixing"
レビュー5: "Farming is so relaxing and fun"

BERTopicによる自動分類:
↓

Topic 0 (Story): レビュー1, 2
  ← "story"と"characters"が共通
  代表単語: story, characters, narrative, plot

Topic 1 (Bugs): レビュー3, 4
  ← "crashes"と"bugs"が共通
  代表単語: crash, bugs, fix, unplayable

Topic 2 (Farming): レビュー5
  ← "farming"について
  代表単語: farming, relaxing, farm, crops
```

**重要**: ポジティブ/ネガティブは関係なく、「話題」でグループ化される
- レビュー1（Story好き）とレビュー2（Story嫌い）は同じTopic 0に分類

---

## どうやって区分しているのか？

BERTopicは以下の4ステップで自動的にトピックを見つけます：

### ステップ1: 埋め込み（Embedding）

各レビューを数値ベクトル（数字の列）に変換

```python
"Story is great"  → [0.2, 0.8, 0.1, 0.3, ...]  # 384次元のベクトル
"Story is boring" → [0.3, 0.7, 0.2, 0.4, ...]  # 似たベクトル
"Game crashes"    → [0.9, 0.1, 0.8, 0.2, ...]  # 違うベクトル
```

**なぜ必要？**: コンピュータは文章を直接比較できないので、数値に変換する

### ステップ2: 次元削減（UMAP）

384次元ベクトルを2-5次元に圧縮（可視化・計算効率化のため）

```
[0.2, 0.8, 0.1, 0.3, ...] (384次元)
↓ 次元削減
[0.5, 0.3] (2次元) ← これなら座標として表示できる
```

### ステップ3: クラスタリング（HDBSCAN）

似たレビューをグループ化

```
2次元空間で近い位置にあるレビューをグループ化:

         │
    ● ●  │      ● ● ●
    ● ●  │      ● ● ●    ← Topic 1 (Bugs)
Topic 0  │      ● ●
(Story)  │
    ● ●  │              ●
    ●    │              ● ● ← Topic 2 (Farming)
─────────┼──────────────────
         │
```

### ステップ4: 代表単語抽出（c-TF-IDF）

各グループで特徴的な単語を抽出

```
Topic 0のレビュー群 → "story", "characters", "narrative", "plot"
Topic 1のレビュー群 → "crash", "bugs", "fix", "unplayable"
Topic 2のレビュー群 → "farming", "relaxing", "farm", "crops"
```

---

## 用語解説

### min_topic_size

**最小トピックサイズ = トピックと認められる最小レビュー数**

```python
min_topic_size = 10  # 10件以上ないとトピックとして認めない

例:
- 15件のレビューがStoryについて → Topic 0 として認められる ✅
- 5件のレビューがCraftingについて → 少なすぎるのでOutlier扱い ❌
```

**なぜ必要？**
- 小さすぎるグループ（2-3件）は「ノイズ」の可能性が高い
- 意味のあるトピックのみを抽出するため

**推奨値**:
- 100件データ: `min_topic_size=5`
- 1000件データ: `min_topic_size=10`
- 10000件データ: `min_topic_size=20-50`

### Outlier（未分類）

**Outlier = どのトピックにも属さないレビュー**

**Outlierになる理由**:

1. **レビュー数が min_topic_size に満たない**
   ```
   "Crafting"について3件しかない
   → min_topic_size=10には満たない
   → Outlier
   ```

2. **他のレビューと似ていない（ユニークすぎる）**
   ```
   "fye"
   "3e5tyhrertgheth"
   → 意味不明 → Outlier
   ```

3. **複数のトピックにまたがっている**
   ```
   "Story is great but bugs ruin it"
   → StoryとBugsの両方に関連
   → どちらにも分類しづらい → Outlier
   ```

**Outlier率の目安**:
- **10-30%**: 良好（ほとんどのレビューが分類できている）
- **30-50%**: 普通（やや多いが許容範囲）
- **50%以上**: 問題（min_topic_sizeを下げるか、データ量を増やす）

### ngram_range

**n-gram = 連続する単語の組み合わせ**

```python
ngram_range=(1, 2)  # 1単語 + 2単語の組み合わせ

例: "open world game"
↓
1-gram: "open", "world", "game"
2-gram: "open world", "world game"
```

**なぜ必要？**
- "open world"のような複合語を1つの単語として扱える
- "multiplayer"と"online play"を同じ概念として認識しやすくなる

### ストップワード除去

**ストップワード = 意味のない一般的な単語**

```python
stop_words='english'  # 英語のストップワードを除去

除去される単語:
"the", "and", "it", "is", "to", "of", "in", ...

除去前: "the game is very good and fun"
除去後: "game very good fun"
```

**なぜ必要？**
- "the", "and"などはどのレビューにも出現するため、トピックの特徴にならない
- 除去することで、より意味のある単語（"story", "bugs"等）が代表単語になる

---

## キーワード検索との違い

### キーワード検索の問題点

```python
# キーワード検索
"multiplayer"を検索
↓
"multiplayer"が含まれるレビューのみ見つかる

問題:
- "online play" は見つからない
- "co-op" は見つからない
- "PvP" は見つからない
- 事前にキーワードを知っている必要がある
```

### トピック抽出の利点

```python
# トピック抽出
自動的に「マルチプレイ関連」のグループを発見
↓
Topic 3: Multiplayer
代表単語: "multiplayer", "online", "co-op", "PvP", "friends"

利点:
✅ 事前にキーワードを知らなくても自動で発見
✅ 類義語も自動でグループ化
✅ 想定外のトピックも発見できる
```

### 使い分け

| 用途 | キーワード検索 | トピック抽出 |
|------|-------------|------------|
| **既知のトピックを探す** | ✅ 速い | △ やや遅い |
| **未知のトピックを発見** | ❌ できない | ✅ 自動発見 |
| **類義語も含めて探す** | ❌ 手動で列挙 | ✅ 自動 |
| **トレンド分析** | △ 難しい | ✅ 簡単 |

---

## 実装例

### 基本的な使い方

```python
from src.nlp.topic import (
    filter_english_reviews,
    create_topic_model,
    extract_topics,
    print_topic_summary
)
import pandas as pd

# 1. データ読み込み
df = pd.read_csv('data/train/reviews_10000.csv')

# 2. 英語レビューのみフィルタリング
df_english = filter_english_reviews(df)
texts = df_english['review_text'].tolist()

# 3. トピック抽出
topic_model, topics, probs = extract_topics(
    texts,
    min_topic_size=10  # 10件以上でトピック化
)

# 4. 結果表示
print_topic_summary(topic_model, topics, texts)
```

### 出力例

```
================================================================================
📊 トピック抽出結果サマリー
================================================================================
抽出トピック数: 22
処理レビュー数: 8340
Outlier（未分類）: 2840件 (34.1%)
================================================================================

┌─ Topic 0 (#1) ─ 1010件 (12.1%) ─
│ 代表単語: story, characters, narrative, world, quests
│ サンプル:
│   1. The story is amazing and the characters are so well written...
│   2. Best RPG story I've ever experienced...
│   3. Story is boring and predictable...
└────────────────────────────────────────────────────────────────────────────

┌─ Topic 1 (#2) ─ 560件 (6.7%) ─
│ 代表単語: crash, bugs, unplayable, fix, performance
│ サンプル:
│   1. Game crashes constantly, completely unplayable...
│   2. Too many bugs, developers need to fix this...
│   3. Performance is terrible, needs optimization...
└────────────────────────────────────────────────────────────────────────────

┌─ Topic 4 (#3) ─ 300件 (3.6%) ─
│ 代表単語: farming, cozy, relaxing, farm, crops
│ サンプル:
│   1. Love the farming mechanics, so relaxing...
│   2. Best farming sim I've played...
│   3. Farming gets tedious after a while...
└────────────────────────────────────────────────────────────────────────────
```

---

## まとめ

### トピック抽出の利点

1. **自動発見**: 事前にキーワードを知らなくても、自動でトピックを発見
2. **類義語のグループ化**: "multiplayer", "online", "co-op"を自動で同じグループに
3. **トレンド分析**: 時系列でトピックの変化を追跡できる
4. **大量データの整理**: 1万件のレビューを数十個のトピックに要約

### 注意点

- **英語のみ対応**: 日本語・中国語・ロシア語は除外する必要がある
- **パラメータ調整**: `min_topic_size`はデータ量に応じて調整
- **Outlier**: 30-50%は許容範囲
- **解釈が必要**: Topic 0が「何のトピックか」は人間が判断する

---

## 関連ドキュメント

- **[感情分析（Sentiment Analysis）](Sentiment-Analysis-Validation)**: レビューのポジティブ/ネガティブを判定
- **[BERTopic公式ドキュメント](https://maartengr.github.io/BERTopic/)**: BERTopicの詳細

---

🤖 Generated with [Claude Code](https://claude.com/claude-code)
