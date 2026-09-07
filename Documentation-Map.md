# ドキュメントマップ

Wiki全ページの繋がりを1枚にしたもの。用途は2つ。

- **どこから読むか**を決める
- **どのページが孤立しているか**を見つける

実測: **47ページ / 107本のリンク**（Home とこのページを除く・2026-09-07時点）。
ページを追加したりリンクを張り替えたら、このページも作り直すこと。作り方は `.claude/rules/wiki.md`。

分類は人が決めたものではなく、**リンクの繋がり方から機械的に検出**している（貪欲モジュラリティ最大化・モジュラリティ 0.514）。
そのため Home のジャンル分けとは一致しない。一致しない場所があれば、それ自体が見どころになる。

---

## 全体図

線は「互いにリンクしている」ことだけを表す。向きは情報を持たないので矢印は使わない。

```mermaid
flowchart LR
    A["データの測り方と時系列<br/>14ページ"]
    B["学習と評価<br/>13ページ"]
    C["モデルの中身とNLP<br/>13ページ"]
    D["性能とベンチマーク<br/>4ページ"]
    E["どこにも繋がっていない<br/>3ページ"]

    B --- A
    C --- A
    B --- C
    B --- D
    C --- D
```

（並び順を変えた版を描き比べ、線が箱を貫通しないものを採用している）

ブロック間の線の本数は次のとおり。

| 繋がり | 本数 |
|---|---|
| データの測り方と時系列 — 学習と評価 | 6 |
| データの測り方と時系列 — モデルの中身とNLP | 5 |
| 学習と評価 — モデルの中身とNLP | 4 |
| 学習と評価 — 性能とベンチマーク | 2 |
| モデルの中身とNLP — 性能とベンチマーク | 1 |

**読み始めるなら「データの測り方と時系列」から。** 3ブロックすべてと繋がっていて、
このプロジェクトで実際に判断を迫られた話題がここに集まっている。

---

## ⚠️ どこにも繋がっていない3ページ

このマップの本来の用途。以下は他のどのページからもリンクされておらず、リンクもしていない。

- **[クラウドGPUの検討](Cloud-GPU-Analysis)**
- **[ゲームレビューのデータセット](Game-Review-Datasets)**
- **[言語の選定](Language-Selection-Analysis)**

孤立していること自体は問題ではない（単独で完結する調査もある）。ただし
**本文から関連ページへ導線が無い**ので、Home 以外からは辿り着けない状態になっている。

線が1本しか無いページも、次に切れやすいところとして挙げておく。

| ページ | 唯一の繋がり先 |
|---|---|
| [推論パイプライン](Inference-Pipeline) | [テキスト正規化](Text-Normalization) |
| [NaN（欠損データ）](NaN-Missing-Data) | [時系列データの密度と粒度](Time-Series-Data-Density) |
| [感情分析の妥当性検証](Sentiment-Analysis-Validation) | [ファインチューニングのベンチマーク](Finetuning-Benchmark) |
| [標準偏差](Standard-Deviation) | [平均と中央値の使い分け](Mean-vs-Median) |
| [langdetect](langdetect) | [ヒューリスティック自動分類](Heuristic-Classification) |

---

## ブロック1: データの測り方と時系列（14ページ・37本）

**「何をどう測るか」で結論が変わる**という話が集まっている。このプロジェクトで
実際に結論を訂正した経験は、ほとんどここに記録されている。

図は中心ページ（最も多く繋がっている [時系列データの密度と粒度](Time-Series-Data-Density)）と
その繋がり先だけを描いている。残りの線は下の表で補う。

```mermaid
flowchart TB
    H["時系列データの<br/>密度と粒度"]
    H --- A["パネル設計"]
    H --- B["代表性"]
    H --- C["需要スコア"]
    H --- D["収集が途中で<br/>切れていることに気づく"]
    H --- E["予測結果の見せ方"]
    H --- F["季節性"]
    H --- G["平均と中央値"]
    H --- I["学習用データと<br/>測定用データの違い"]
    H --- J["NaN（欠損データ）"]
```

| ページ | 繋がり | 内容 |
|---|---|---|
| **[時系列データの密度と粒度](Time-Series-Data-Density)** | 9 | 「時点×値」の表を作れるか・1マスあたりの件数 |
| **[パネル設計（誰を追い続けるか）](Panel-Design)** | 9 | 顔ぶれが変わると合計が読めない・全期間そろった土台 |
| **[代表性（Representativeness）](Representativeness)** | 8 | サンプルが母集団の縮図か・サンプリングバイアス |
| **[需要スコア（Demand Score）](Demand-Score)** | 7 | 測れないものを測れるもので代用する合成指標 |
| **[収集が途中で切れていることに気づく](Silent-Truncation)** | 6 | エラーが出ないまま欠けるデータ |
| **[予測結果の見せ方](Forecast-Output-Design)** | 5 | 実数とシェアの併記・不確実性の描き方 |
| **[件数で均衡させても、量では偏る](Count-vs-Volume-Balance)** | 5 | 選定は件数で書き、集計は量で決まる |
| **[季節性（Seasonality）](Seasonality)** | 5 | 毎年くり返す波・シェアで測ると消える |
| **[交絡（Confounding）](Confounding)** | 5 | 第三の要因が答えをすり替える・期待値との差で見る |
| **[学習用データと測定用データの違い](Training-Data-vs-Measurement-Data)** | 5 | 鍛えるためのデータと測るためのデータ |
| **[平均と中央値の使い分け](Mean-vs-Median)** | 5 | 外れ値に引っ張られる平均・スパイクのある系列 |
| **[データ源が本当に何を返しているか確かめる](Verifying-Data-Sources)** | 3 | 名前は仕様ではない・独立した指標で検算する |
| **[NaN（欠損データ）](NaN-Missing-Data)** | 1 | 空白のマスをどう扱うか |
| **[標準偏差（Standard Deviation）](Standard-Deviation)** | 1 | ばらつきの大きさ・「平均±SD」の読み方 |

---

## ブロック2: 学習と評価（13ページ・29本）

**モデルを鍛え、正しく測る**ための概念。分野を問わず通じるものが多い。

```mermaid
flowchart TB
    H["汎化性能"]
    H --- A["Out-of-Distribution"]
    H --- B["McNemar検定"]
    H --- C["クロスバリデーション"]
    H --- D["対照実験"]
    H --- E["Train/Val/Test Split"]
    H --- F["データリーケージ"]
    H --- G["過学習"]
    H --- I["Precision / Recall / F1"]
```

| ページ | 繋がり | 内容 |
|---|---|---|
| **[汎化性能（Generalization）](Generalization)** | 8 | 未知データへの対応力・過学習との関係 |
| **[Out-of-Distribution（OOD）](Out-of-Distribution)** | 6 | 学習と本番のデータ傾向のズレ |
| **[McNemar検定](McNemar-Test)** | 6 | 精度差が誤差かを検定する |
| **[クロスバリデーション](Cross-Validation)** | 5 | 交差検証の仕組み・使い分け |
| **[対照実験（Controlled Experiment）](Controlled-Experiment)** | 5 | 比較の信頼性・独立変数と統制変数 |
| **[Train/Val/Test Split](Train-Val-Test-Split)** | 5 | データセット分割の役割 |
| **[データリーケージ（Data Leakage）](Data-Leakage)** | 5 | 評価の公平性が壊れる現象 |
| **[ドメイン適応事前学習（DAPT）](Domain-Adaptive-Pretraining)** | 4 | 分野の言い回しに慣れさせる追加学習 |
| **[Precision / Recall / F1スコア](Precision-Recall-F1)** | 4 | 混同行列・誤検出と見逃し |
| **[Hard-example mining](Hard-Example-Mining)** | 4 | 間違える難例に学習を集中させる |
| **[過学習（Overfitting）](Overfitting)** | 3 | なぜ起きるのか・防ぐ方法 |
| **[Masked Language Modeling](Masked-Language-Modeling)** | 2 | 穴埋めで言語を学ぶ仕組み |
| **[ランダムシード選択ガイド](Random-Seed-Selection)** | 1 | 乱数を固定すべき箇所 |

---

## ブロック3: モデルの中身とNLP（13ページ・19本）

**モデルが内部で何をしているか**と、**テキストをどう扱うか**。
密度が24%と低く、他の2ブロックより繋がりが薄い。

```mermaid
flowchart TB
    H["DistilBERT"]
    H --- A["埋め込み（Embedding）"]
    H --- B["Layer Integrated Gradients"]
    H --- C["寄与度スコアの集約"]
    H --- D["テキスト正規化"]
    H --- E["ハイパーパラメータと<br/>モデルパラメータ"]
```

| ページ | 繋がり | 内容 |
|---|---|---|
| **[DistilBERT](DistilBERT)** | 5 | 使っている言語モデルの仕組み |
| **[ヒューリスティック自動分類](Heuristic-Classification)** | 4 | ルールベース分類・機械学習との使い分け |
| **[Layer Integrated Gradients](Layer-Integrated-Gradients)** | 4 | どの単語が判定に効いたかを調べる |
| **[埋め込み（Embedding）](Embedding)** | 4 | 言葉を数のベクトルにする |
| **[モデルの解釈性](Model-Interpretability)** | 4 | なぜそう判定したのかを調べる考え方 |
| **[寄与度スコアの集約](Attribution-Score-Aggregation)** | 3 | 単語ごとの寄与をどうまとめるか |
| **[BERTopic（トピック抽出）](Topic-Extraction-BERTopic)** | 3 | 話題を教師なしで見つける |
| **[次元削減とクラスタリング](Dimensionality-Reduction-Clustering)** | 3 | UMAP・HDBSCAN・次元の呪い |
| **[テキスト正規化](Text-Normalization)** | 3 | 表記ゆれをそろえる・消しすぎる危険 |
| **[ハイパーパラメータとモデルパラメータ](Hyperparameters-vs-Model-Parameters)** | 2 | 2種類のパラメータの違い |
| **[推論パイプライン](Inference-Pipeline)** | 1 | 学習済みモデルを使う実装パターン |
| **[クラス分類（Classification）](Classification)** | 1 | 二値/多クラス/マルチラベル |
| **[langdetect](langdetect)** | 1 | 言語判定ライブラリの仕組み |

---

## ブロック4: 性能とベンチマーク（4ページ・4本）

**どれくらいの速さ・精度が出るか**を実測した記録。

```mermaid
flowchart TB
    H["ファインチューニングの<br/>ベンチマーク"]
    H --- A["FeasibilityとBenchmarkの違い"]
    H --- B["GPUベンチマーク結果"]
    H --- C["感情分析の妥当性検証"]
```

| ページ | 繋がり | 内容 |
|---|---|---|
| **[ファインチューニングのベンチマーク](Finetuning-Benchmark)** | 3 | 学習にかかる時間と条件 |
| **[GPUベンチマーク結果](GPU-Benchmark-Results)** | 2 | 手元のGPUで何ができるか |
| **[FeasibilityとBenchmarkの違い](Feasibility-vs-Benchmark)** | 2 | 「やれるか」と「どれくらい良いか」 |
| **[感情分析の妥当性検証](Sentiment-Analysis-Validation)** | 1 | 出た精度を信じてよいかの確認 |

---

## 関連ドキュメント

- **[Home](Home)** - ジャンル別の一覧（人が決めた分類）
