# ゲームレビューデータセット比較

**調査日**: 2026-04-01

---

## 📊 調査結果サマリー

### 英語データセット
✅ **大規模データセットが豊富**（600万～3,700万件）
✅ **Steam公式データが多数**（Kaggle、Hugging Face、Mendeley等）
✅ **感情分析に最適化**（ラベル付き済み）

### 日本語データセット
❌ **単独の日本語特化データセットは見つからず**
⚠️ **多言語データセット内に含まれる**（フィルタリングが必要）
⚠️ **データ量は英語の1/20程度**（推定）

---

## 🔍 英語データセット詳細

### 推奨データセット

#### 1. **Steam Games Metadata and Player Reviews (2020–2024)** ⭐ 最推奨
- **提供元**: Mendeley Data
- **規模**: **3,100万件以上のレビュー**、23,000以上のゲーム
- **期間**: 2020年1月～2024年12月
- **収集時期**: 2024年11月～2025年1月
- **言語**: 多言語対応（言語フィールドあり）
- **特徴**:
  - ゲームメタデータも含む
  - 構造化データ（レビューテキスト、言語、評価、投票数等）
  - 最新のデータ
- **URL**: https://data.mendeley.com/datasets/jxy85cr3th/2
- **判定**: ✅ **このプロジェクトに最適**

---

#### 2. **Steam Dataset 2025: Multi-Modal Gaming Analytics**
- **提供元**: Kaggle (crainbramp)
- **規模**: 239,664アプリケーション、**104万件以上のレビュー**
- **更新**: 2025年
- **特徴**:
  - ゲーム、DLC、ソフトウェア、メディアを含む
  - GitHub・Zenodoでも公開
- **URL**: https://www.kaggle.com/datasets/crainbramp/steam-dataset-2025-multi-modal-gaming-analytics
- **判定**: ✅ 推奨

---

#### 3. **100 Million+ Steam Reviews**
- **提供元**: Kaggle (kieranpoc)
- **規模**: **1億件以上のレビュー**
- **特徴**:
  - 超大規模データセット
  - Steam公式データ
- **URL**: https://www.kaggle.com/datasets/kieranpoc/steam-reviews
- **判定**: ⚠️ 規模が大きすぎる可能性（GTX 1060では処理が重い）

---

#### 4. **Steam Review Dataset (6.4 Million Reviews)**
- **提供元**: ResearchGate / 学術研究用
- **規模**: **640万件の英語レビュー**
- **感情ラベル**: ✅ Positive/Negative
- **特徴**:
  - 学術研究で使用実績あり
  - BERT、RoBERTa等のトランスフォーマーモデルでテスト済み
- **判定**: ✅ 推奨（感情分析に最適化済み）

---

#### 5. **Steam Review Dataset (3.6 Million Reviews, 2016)**
- **提供元**: ResearchGate
- **規模**: **364万件の英語レビュー**、6,158ゲーム
- **カバー率**: Steam全ゲームの80%以上
- **特徴**:
  - 感情ラベル付き
  - Usefulness、Funny等のメタデータあり
- **URL**: https://www.researchgate.net/publication/311677831_Steam_Review_Dataset_-_new_large_scale_sentiment_dataset
- **判定**: ✅ 推奨（古いが高品質）

---

### Hugging Face データセット

#### 6. **recommender-system/steam-review-and-bundle-dataset**
- **提供元**: Hugging Face
- **特徴**:
  - Steamレビュー + バンドル情報
  - 推薦システム用に最適化
- **URL**: https://huggingface.co/datasets/recommender-system/steam-review-and-bundle-dataset
- **判定**: ⚠️ レビューテキストが主目的でない可能性

---

#### 7. **ilos-vigil/steam-review-aspect-dataset**
- **提供元**: Hugging Face
- **規模**: 1,100件の英語レビュー（train: 900, test: 200）
- **特徴**:
  - 8つのレビュー側面でアノテーション済み
  - アスペクトベース感情分析用
- **URL**: https://huggingface.co/datasets/ilos-vigil/steam-review-aspect-dataset
- **判定**: ❌ 小規模すぎる

---

### その他のKaggleデータセット

- **Steam Reviews Dataset 2021** (najzeko): 言語フィールドあり
- **Steam Games Dataset 2025** (artermiloff): 最新
- **Steam Games Dataset 2021-2025 (65k+)** (jypenpen54534): 6.5万ゲーム
- **Player Perspectives Dataset** (Gigasheet): 290ゲーム、約100万レビュー

---

## 🇯🇵 日本語データセット詳細

### 結論
**単独の日本語ゲームレビューデータセットは見つかりませんでした。**

### 代替手段

#### 1. **多言語データセットから日本語をフィルタリング**
- **データセット**: Steam Games Metadata and Player Reviews (2020–2024)
- **方法**: 言語フィールドで`language == "japanese"`でフィルタ
- **推定件数**: 約50万～150万件（全体3,100万件の1.7%）
- **メリット**:
  - ✅ 最新データ
  - ✅ 構造化済み
  - ✅ Steam公式データ
- **デメリット**:
  - ❌ 英語の1/20程度のデータ量
  - ❌ ネガティブ率45%（バイアスあり）

---

#### 2. **Steam APIで直接収集**
- **方法**: Steam APIの`language=japanese`パラメータで日本語レビュー取得
- **レート制限**: 100レビュー/リクエスト、約7,500レビュー/分
- **推定収集時間**:
  - 10,000件: 約2分
  - 100,000件: 約15分
  - 1,000,000件: 約2時間
- **メリット**:
  - ✅ 最新データ
  - ✅ 必要な量だけ収集可能
  - ✅ コントロールしやすい
- **デメリット**:
  - ❌ 収集に時間がかかる
  - ❌ APIキーが必要

---

#### 3. **日本語NLPデータセット（参考）**
**注意**: ゲームレビュー以外の日本語データセット

- **JAQKET**: クイズQAデータセット（ゲーム不関連）
- **日本語Wikipedia**: 一般テキスト
- **livedoorニュース**: ニュース記事

**判定**: ❌ ゲームレビューではないため不適

---

## 💡 推奨アクション

### Option 1: 英語データセット使用（最推奨）

**使用データセット**: Steam Games Metadata and Player Reviews (2020–2024)
- **規模**: 3,100万件
- **期間**: 2020-2024年（最新）
- **提供元**: Mendeley Data
- **URL**: https://data.mendeley.com/datasets/jxy85cr3th/2

**理由**:
1. ✅ **最大規模**かつ**最新**のSteamレビューデータ
2. ✅ **構造化済み**（レビューテキスト、言語、評価、投票数等）
3. ✅ **学術研究向け**で信頼性が高い
4. ✅ GTX 1060でも処理可能（サンプリングして10万～100万件使用）
5. ✅ 事前学習済みDistilBERTで即座に感情分析可能

**次のステップ**:
1. Mendeley Dataからダウンロード
2. 英語レビューのみフィルタリング
3. サンプリング（10万件程度）で動作確認
4. GPU性能を見ながら規模拡大

---

### Option 2: 日本語データセット使用（条件付き）

**使用データセット**: Steam Games Metadata and Player Reviews (2020–2024) + 言語フィルタ
- **規模**: 推定50万～150万件（全体の1.7%）
- **方法**: `language == "japanese"`でフィルタ

**理由**:
1. ✅ 日本市場特化の分析が可能
2. ✅ 最新データ
3. ⚠️ データ量が英語の1/20
4. ⚠️ ネガティブ率45%（バイアスあり）

**必須の事前確認**:
1. データセットダウンロード後、日本語レビュー数を確認
2. 10万件以上あれば進行可能
3. 10万件未満なら英語に切り替え

**次のステップ**:
1. Mendeley Dataからダウンロード
2. 日本語レビュー数をカウント
3. 10万件以上なら日本語で進める
4. 事前学習済み日本語BERTを使用（例: `cl-tohoku/bert-base-japanese`）

---

### Option 3: Steam APIで自前収集（非推奨）

**理由**:
- ❌ 既存データセットで十分
- ❌ 収集に時間がかかる
- ❌ APIレート制限に注意が必要
- ❌ データの前処理・クリーニングが必要

**判定**: 既存データセットで不足した場合のみ検討

---

## 📋 データセット比較表

| データセット | 規模 | 言語 | 更新年 | 感情ラベル | 提供元 | 推奨度 |
|------------|------|------|--------|----------|--------|--------|
| Steam Metadata & Reviews (2020-2024) | 3,100万件 | 多言語 | 2024 | ✅ | Mendeley | ⭐⭐⭐⭐⭐ |
| Steam Dataset 2025 | 104万件 | 多言語 | 2025 | ✅ | Kaggle | ⭐⭐⭐⭐ |
| Steam Review (6.4M) | 640万件 | 英語 | 不明 | ✅ | ResearchGate | ⭐⭐⭐⭐ |
| Steam Review (3.6M, 2016) | 364万件 | 英語 | 2016 | ✅ | ResearchGate | ⭐⭐⭐ |
| 100M+ Steam Reviews | 1億件以上 | 多言語 | 不明 | ✅ | Kaggle | ⚠️ 大きすぎ |
| steam-review-and-bundle | 不明 | 不明 | 不明 | 不明 | Hugging Face | ⭐⭐ |
| steam-review-aspect | 1,100件 | 英語 | 不明 | ✅ | Hugging Face | ❌ 小さすぎ |

---

## 🎯 最終推奨

### プロジェクトに最適なデータセット

**Steam Games Metadata and Player Reviews (2020–2024)**
- **URL**: https://data.mendeley.com/datasets/jxy85cr3th/2
- **規模**: 3,100万件以上
- **言語**: 英語推奨（日本語も可能だが要確認）
- **理由**:
  - 最大規模 + 最新
  - 学術研究向けで信頼性高
  - GTX 1060で処理可能（サンプリング使用）
  - DistilBERTで即座に感情分析可能

### 次のアクション
1. ✅ データセットをダウンロード
2. ✅ データ構造を確認
3. ✅ 英語/日本語のレビュー数を確認
4. ✅ サンプリング（10万件）で動作確認
5. ✅ 感情分析の精度評価

---

## 📝 補足情報

### MeCabについて
**MeCab**は形態素解析器（トークナイザー）であり、データセットではありません。

- **用途**: 日本語テキストを単語に分割
- **例**: 「ゲームが面白い」→「ゲーム」「が」「面白い」
- **使用場面**: 日本語BERTの前処理で使用される場合がある
- **このプロジェクトでの必要性**:
  - 日本語を選択した場合、事前学習済み日本語BERTを使用するため、**MeCabは不要**
  - 日本語BERTは既にトークナイザーを内蔵

### 日本語BERTの選択肢
日本語で進める場合の事前学習済みモデル：
- **cl-tohoku/bert-base-japanese**: 東北大学NLP研究室
- **bert-base-japanese-whole-word-masking**: 京都大学
- **rinna/japanese-roberta-base**: Rinna社

---

## 🔄 更新履歴
- 2026-04-01: 初版作成（英語・日本語データセット調査）

---

## 関連ドキュメント

- **[学習用データと測定用データの違い](Training-Data-vs-Measurement-Data)** - 集めたデータを何に使うか
