# Game Demand Forecast - Wiki

ゲーム業界のプレイヤー需要予測システムのドキュメント

各ジャンルをクリックすると開きます。

> 🗺️ **[ドキュメントマップ](Documentation-Map)** — 全59ページが実際にどう繋がっているかの図。
> どこから読むか迷ったとき、どのページが孤立しているかを見たいときはこちら。

---

## 📚 技術ドキュメント

<details>
<summary><b>機械学習の基礎知識</b> — 分野を問わず通じる概念（学習・評価・データ設計・実験の進め方）</summary>

- **[Train/Val/Test Split](Train-Val-Test-Split)** - データセット分割の役割と必要性（学習・検証・テストの違い）
- **[NaN（欠損データ）](NaN-Missing-Data)** - NaNとは何か、発生理由、対処法
- **[過学習（Overfitting）](Overfitting)** - 過学習とは何か、なぜ起きるのか、防ぐ方法（Issue #6の実例付き）
- **[汎化性能（Generalization）](Generalization)** - 未知データへの対応力・Test Accの正体・過学習との関係
- **[データリーケージ（Data Leakage）](Data-Leakage)** - 評価の公平性が壊れる現象・3パターン・防ぎ方
- **[Out-of-Distribution（OOD）とドメインシフト](Out-of-Distribution)** - 学習と本番のデータ傾向のズレ・分布の概念
- **[対照実験（Controlled Experiment）](Controlled-Experiment)** - 比較の信頼性・独立変数/統制変数/従属変数
- **[代表性（Representativeness）](Representativeness)** - サンプルが母集団の縮図か・サンプリングバイアス
- **[学習用データと測定用データの違い](Training-Data-vs-Measurement-Data)** - 鍛えるためのデータと測るためのデータ・クラス均衡と自然比率・増量では直らない歪み
- **[需要スコア（Demand Score）](Demand-Score)** - 測れないものを測れるもので代用する合成指標・需要の「大きさ」と「充足度」を分ける・重み付けが信号を消す罠・正解データが無い問題
- **[クラス分類（Classification）](Classification)** - 二値/多クラス/マルチラベルの違い・softmaxとsigmoid・回帰/クラスタリングとの区別
- **[次元削減とクラスタリング（UMAP・HDBSCAN）](Dimensionality-Reduction-Clustering)** - 次元とは何か・次元の呪い・教師なしでグループを作る・k-meansとの違い・Outlier
- **[Precision / Recall / F1スコア](Precision-Recall-F1)** - 混同行列・誤検出と見逃し・Accuracyとの違い
- **[McNemar検定](McNemar-Test)** - 同じデータで2モデルを比較・精度差が誤差か検定・食い違いサンプルに注目
- **[標準偏差（Standard Deviation）](Standard-Deviation)** - ばらつきの大きさ・「平均±SD」の読み方・安定性の指標
- **[平均絶対誤差（MAE）](Mean-Absolute-Error)** - 予測と実際のずれの大きさを向きを無視して平均する・二乗平均平方根誤差（RMSE）や平均絶対パーセント誤差（MAPE）との違い・大きさの違う系列は比で比べる
- **[平均と中央値の使い分け](Mean-vs-Median)** - 外れ値に引っ張られる平均・スパイクのある系列を平均で測ると使えないものが混ざる
- **[交絡（Confounding）](Confounding)** - 第三の要因が答えをすり替える・期待値との差で見る・差が出ても因果ではない
- **[Hard-example mining](Hard-Example-Mining)** - 間違える難例に学習を集中・ラベルノイズとの注意
- **[推論パイプライン（Inference Pipeline）](Inference-Pipeline)** - 学習済みモデルを使うための実装パターン
- **[ランダムシード選択ガイド](Random-Seed-Selection)** - 乱数が使われる段階・固定すべき箇所・本番モデルの選び方
- **[FeasibilityとBenchmarkの違い](Feasibility-vs-Benchmark)** - 「やれるか(GO/NO-GO)」と「どれくらい良いか(性能)」の区別
- **[ハイパーパラメータとモデルパラメータ](Hyperparameters-vs-Model-Parameters)** - 2種類のパラメータの違いと調整方法
- **[クロスバリデーション](Cross-Validation)** - 交差検証の仕組み・通常分割との違い・使い分け
- **[ヒューリスティック自動分類](Heuristic-Classification)** - ルールベース分類の仕組み・機械学習との使い分け
- **[残余カテゴリ（「それ以外」を箱にしない）](Residual-Category)** - 判定できなかったものが混ざる・成果物に使う箱を残余にしない・未分類は計測器になる
- **[黙って既定値に戻る（Silent Fallback）](Silent-Fallback)** - 指定し忘れてもエラーにならない既定値の落とし穴・一部だけ直ると効いているように見える・省略できなくする/入口を1つにする
- **[標本サイズと結論](Sample-Size-Effects)** - 増やすと結論が覆ることがある・「両立しない」は標本の影かもしれない・物差しは作り直しにならない
- **[階層的な粒度調整](Hierarchical-Granularity)** - 束ねて粗くする・入れ子だから比較できる・散らばりで代償を測る・束ねない選択

</details>

<details>
<summary><b>感情分析・NLP</b> — 自然言語処理・事前学習・テキスト前処理</summary>

- **[埋め込み（Embedding）](Embedding)** - 文章を数字の並びにする・意味が近いと数字も近い・コサイン類似度・数字自体に意味は無い
- **[閉じた語彙と開いた語彙](Closed-Vocabulary)** - 手で書くリストが続くかは語の集まりに上限があるかで決まる・閉じた語彙には一度だけ印を付ける・開いた語は閉じた語彙に写す
- **[Masked Language Modeling（MLM）](Masked-Language-Modeling)** - 単語を隠して当てる穴埋め事前学習・自己教師あり・ラベル不要
- **[ドメイン適応事前学習（DAPT）](Domain-Adaptive-Pretraining)** - 微調整の前に未ラベルドメインテキストでMLM・ドメインの言語に慣れさせる
- **[テキスト正規化](Text-Normalization)** - 表記を標準形に揃える前処理・スラング/顔文字対応・「正規化」の用語注意

</details>

<details>
<summary><b>時系列予測</b> — 時間軸に並べたデータの扱い</summary>

- **[時系列データの密度と粒度](Time-Series-Data-Density)** - 「時点×値」の表を作れるか・1マスあたりの件数・件数で集めるか期間で集めるか
- **[季節性（Seasonality）](Seasonality)** - 毎年くり返す波の見つけ方・トレンドとの違い・シェアで測ると季節性が消える
- **[既知の出来事を予測に渡す](Known-Events)** - 1回きりの山を季節と取り違えない・どの出来事をどの系列に渡すか・一時的な山と水準の段差
- **[時系列は未来を隠して測る](Time-Series-Holdout)** - ランダムに混ぜると未来が見える・同じ時点で切る・調整用の確かめ期間・切る時点をずらして測る
- **[単純な予測と比べる（ベースライン）](Naive-Baseline)** - 誤差だけでは良し悪しが分からない・平均や去年と同じと比べる・比と勝った本数で見る・勝ちの基準に余裕を持たせる
- **[パネル設計（誰を追い続けるか）](Panel-Design)** - 顔ぶれが変わると合計が読めない・全期間そろった土台・偏りを防ぐのは上限ではなく下限
- **[収集が途中で切れていることに気づく](Silent-Truncation)** - エラーが出ないまま欠けるデータ・停止理由の記録・切れ目の密度で見分ける
- **[件数で均衡させても、量では偏る](Count-vs-Volume-Balance)** - 選定条件は件数で書き集計は量で決まる・乖離の測り方・量の違いは情報か偏りか
- **[データ源が本当に何を返しているか確かめる](Verifying-Data-Sources)** - 名前は仕様ではない・独立した指標で検算する・静かに下流へ伝わる被害
- **[中断できる収集（書く順序が結果を決める）](Resumable-Collection)** - 欠けは気づけず重複は直せる・本体を書いてから進捗を記録する・件数で切り詰める
- **[共起とリフト](Lift-and-Cooccurrence)** - 出現で数えると全部が関係する・全体と比べて何倍か・組み合わせは二乗で増える

</details>

<details>
<summary><b>モデルの解釈性</b> — なぜそう判定したのかを調べる手法</summary>

- **[モデルの解釈性](Model-Interpretability)** - Explainable AI・Attention/SHAP/LIME/Integrated Gradients の比較
- **[Layer Integrated Gradients](Layer-Integrated-Gradients)** - 勾配積分による寄与度算出の仕組み・ベースライン・「Layer」の意味
- **[アトリビューション集計指標](Attribution-Score-Aggregation)** - mean_score / total_score の意味と使い分け

</details>

<details>
<summary><b>ライブラリ</b> — 使っているモデル・ツールの仕組み</summary>

- **[DistilBERT](DistilBERT)** - 軽量版BERTモデル・知識蒸留・WordPiece Tokenizer・本プロジェクトでの使い方
- **[BERTopic（トピック抽出）](Topic-Extraction-BERTopic)** - 4ステップでトピック抽出する仕組み・用語解説・使い方
- **[Prophet（時系列予測ライブラリ）](Prophet)** - トレンド＋季節性＋出来事の足し算で先を予測する・よく触る設定・学習が終わらない/結果が動く落とし穴
- **[langdetect](langdetect)** - 言語検出ライブラリの仕組み・英語信頼スコアの計算方法・閾値の根拠

</details>

<details>
<summary><b>GPU・環境</b> — ハードウェア性能と実行環境の検討</summary>

- **[GPU Benchmark Results](GPU-Benchmark-Results)** - GTX 1060 6GBの性能評価結果
- **[Cloud GPU Analysis](Cloud-GPU-Analysis)** - クラウドGPU必要性の分析
- **[Finetuning Benchmark](Finetuning-Benchmark)** - DistilBERTファインチューニングベンチマーク結果

</details>

<details>
<summary><b>プロジェクト設計・検証レポート</b> — このプロジェクト固有の調査・判断</summary>

- **[Language Selection Analysis](Language-Selection-Analysis)** - 英語 vs 日本語の言語選択分析
- **[Game Review Datasets](Game-Review-Datasets)** - 利用可能なゲームレビューデータセット比較
- **[成果物の設計（予測結果をどう見せるか）](Forecast-Output-Design)** - 株価チャート型・Y軸を言及数にする理由・充足度の配色と色覚多様性の検証
- **[Sentiment Analysis Validation](Sentiment-Analysis-Validation)** - 感情分析精度検証レポート（Issue #5）

</details>

---

## 📖 プロジェクト情報

メインリポジトリの[CLAUDE.md](https://github.com/rindguitar/game-demand-forecast/blob/main/CLAUDE.md)および[README.md](https://github.com/rindguitar/game-demand-forecast/blob/main/README.md)を参照してください。

---

## 🔄 更新履歴

<details>
<summary>クリックで開閉</summary>


### 2026-10-27
- **改訂**: [BERTopic（トピック抽出）](Topic-Extraction-BERTopic) に「保存したモデルで当てはめると、当てはめ方が黙って変わることがある」節を追加（safetensors では次元削減とクラスタリングが残らず、Outlier 42%→2%）。[黙って既定値に戻る（Silent Fallback）](Silent-Fallback) の登場場面に同じ件を追記（Issue #63）
- **改訂**: [収集が途中で切れていることに気づく](Silent-Truncation) に「先行プレイがあると、発売日より前にレビューがある」例と、発売を増やした85本の収集で起きた2件（HELLDIVERS 2 が上限で発売直後を欠いた・先行プレイ）を追記（Issue #63）

### 2026-10-26
- **改訂**: [需要スコア](Demand-Score) のレビュー数の取得元を `GetAppReviews` に更新（旧 `appreviews` が 2026-10-22 に廃止・Issue #67）

### 2026-10-04
- **新規5ページ**: [Prophet](Prophet) / [単純な予測と比べる](Naive-Baseline) / [平均絶対誤差](Mean-Absolute-Error) / [時系列は未来を隠して測る](Time-Series-Holdout) / [既知の出来事を予測に渡す](Known-Events)。[季節性](Seasonality) に「観測が2〜3周期しかないと、1回きりの出来事を季節と取り違える」節を追加。マップは59ページ・170本で作り直した
- **改訂**: [Issue #60](https://github.com/rindguitar/game-demand-forecast/issues/60) の結果を [Prophet](Prophet)・[既知の出来事を予測に渡す](Known-Events)・[単純な予測と比べる](Naive-Baseline)・[季節性](Seasonality) に追記。[時系列は未来を隠して測る](Time-Series-Holdout) に「候補を多く試すほど、たまたま当たったものを選ぶ」節を追加

### 2026-10-01
- **改訂**: [パネル設計](Panel-Design) に「集めた期間がずれていても、顔ぶれは変わる」節と、減衰期の N の決め方（手元の例に合わせすぎない・くり返す山は外さない）を追加
- **改訂**: [季節性](Seasonality) に「集計の単位で、短い山は薄まる」節と、周期が観測期間より長い出来事は学べないことを追加
- **改訂**: [共起とリフト](Lift-and-Cooccurrence) に「しきい値ぎりぎりの同居は、意味が変わっていることがある」節を追加
- **改訂**: [需要スコア](Demand-Score) に「罠6：需要と供給を、引き算では比べられない」を追加
- **マップ**: 54ページ・143本で作り直した。まとまりが4つから5つに変わり、「話題を作る・束ねる」が独立した

### 2026-09-30
- **新規2ページ**: [黙って既定値に戻る](Silent-Fallback) / [閉じた語彙と開いた語彙](Closed-Vocabulary)
- **改訂**: [残余カテゴリ](Residual-Category) に、証拠に使うタグ自体にも感想が混ざっていた件を追記。関連の深い5ページ（収集が途中で切れる・残余カテゴリ・ルール分類・埋め込み・欠損値）から新しいページへリンク
- **マップ**: 54ページ・141本で作り直した。残余カテゴリと標本サイズが「データ設計と測定」へ移り、「分からないもの・無いものを黙って埋めない」というまとまりができた

### 2026-09-22
- **新規5ページ**: [残余カテゴリ](Residual-Category) / [標本サイズと結論](Sample-Size-Effects) / [階層的な粒度調整](Hierarchical-Granularity) / [中断できる収集](Resumable-Collection) / [共起とリフト](Lift-and-Cooccurrence)
- **改訂**: [埋め込み](Embedding) に「文字列で照合すると取りこぼす」節を追加
- **整理**: 孤立していた3ページ（[クラウドGPU](Cloud-GPU-Analysis) / [レビューデータセット](Game-Review-Datasets) / [言語選択](Language-Selection-Analysis)）を関連ページと相互リンク
- 2026-09-07: 週次時系列を実際に描いて分かったことから3ページを追加（交絡・平均と中央値・季節性）。**過去の結論を2つ訂正**した — 「話題ごとの満足度」がゲームの評判を映していたこと、「季節性は検出できなかった」がシェアで測ったせいだったこと。密度の解説に「平均ではなく中央値で判定する」節、パネル設計に「期間の外で始まっただけでは足りない」節を追加
- 2026-09-02: 収集の偏りに関する2ページを追加（件数と量の均衡は別物・データ源の仕様を確かめる）
- 2026-09-05: トピック抽出の試走（72万件）の実測を反映。学習と割り当ての所要時間・「学習を増やすと細かくなり、細かいほど1つの対象専用になる」トレードオフ・粒度は一律に決めず項目ごとに判定する、を追記
- 2026-09-05: 埋め込み（Embedding）を追加し、トピック抽出の c-TF-IDF・ドキュメントマップのモジュラリティ・収集ページのレート制限に説明を補った（使っているのに説明していない用語の洗い出し）
- 2026-09-05: 次元削減とクラスタリング（UMAP・HDBSCAN）を追加。トピック抽出の②③で何が起きているかを、次元の意味から順に解説
- 2026-09-05: 本収集の完了（24ゲーム・721,799件）を受けて実測値を更新。トピック抽出に「学習と当てはめを分ける」節を追加（数十万件を一度に投げるとメモリが足りなくなる）。パネル設計に「1本の発売が線を作る」節を追加
- 2026-09-02: 時系列の収集で起きた事故から2ページを追加（収集が黙って切れる問題・顔ぶれが変わるパネルの扱い）。密度の解説に「見積もりが母集団の違いで桁ずれする」実例を追記
- 2026-08-31: OODテストセット差し替えに伴い McNemar検定・DAPT の実測値に追記（評価データが変われば有意差の結論も変わる実例）
- 2026-08-27: ドキュメントマップを追加（全38ページの相互リンクを実測し、密に繋がるページをまとめて階層化）
- 2026-08-18: 成果物の設計を追加（株価チャート型・配色を検証ツールで決定）／需要スコアの未確定論点を解消
- 2026-08-18: 需要スコアの骨格を決定し反映（好意度は掛けず軸を分ける／不満と不具合の仕分け／プレイ時間の重み付けの罠）
- 2026-08-18: 需要スコア（Demand Score）解説を追加（Phase 10の最終成果物・Steam APIで取れるもの/取れないものの実測付き）
- 2026-08-18: Home をジャンル別の折り畳み構成に再編（機械学習基礎知識から 感情分析・NLP / 時系列予測 / モデルの解釈性 を分離）
- 2026-08-18: 学習用データと測定用データの違い・時系列データの密度と粒度 の解説を追加（時系列フェーズ着手前のデータ収集設計・Issue #31 / #32）
- 2026-06-05: クラス分類（Classification）解説を追加（二値/多クラス/マルチラベル・回帰/クラスタリングとの区別）
- 2026-06-05: 標準偏差（Standard Deviation）解説を追加（多シード検証の指標・Issue #24）
- 2026-06-05: 基礎知識ページ6本を平易化・圧縮（用語の橋渡し強化）
- 2026-06-04: FeasibilityとBenchmarkの違い 解説を追加（DAPT着手判断・Issue #19）
- 2026-06-04: テキスト正規化 解説を追加（スラング/顔文字対応・Issue #19・用語の注意）
- 2026-06-02: Masked Language Modeling（MLM）解説を追加（事前学習の仕組み・DAPTの土台）
- 2026-06-02: ドメイン適応事前学習（DAPT）・Hard-example mining 解説を追加（Issue #21・Steam特化の打ち手）
- 2026-06-02: McNemar検定 解説を追加（Issue #21・モデル比較の有意差検定）
- 2026-05-28: Precision / Recall / F1スコア 解説を追加
- 2026-05-28: 代表性（Representativeness）解説を追加
- 2026-05-28: 対照実験（Controlled Experiment）解説を追加
- 2026-05-28: Out-of-Distribution（OOD）とドメインシフト 解説を追加
- 2026-05-28: 汎化性能（Generalization）解説を追加
- 2026-05-28: データリーケージ（Data Leakage）解説を追加
- 2026-05-28: DistilBERT 解説をライブラリセクションに追加・BERTopicをライブラリセクションへ移動
- 2026-05-28: Layer Integrated Gradients・アトリビューション集計指標 解説を追加
- 2026-05-20: モデルの解釈性（Explainable AI）解説を追加
- 2026-05-14: ヒューリスティック自動分類解説を追加
- 2026-05-07: クロスバリデーション解説を追加
- 2026-05-07: langdetect解説を追加（英語信頼スコア・ナイーブベイズ分類器・閾値の根拠）
- 2026-04-29: トピック抽出（BERTopic）の解説を追加（トピック抽出実装開始）
- 2026-04-28: ハイパーパラメータとモデルパラメータの基礎知識を追加（ハイパーパラメータチューニング準備）
- 2026-04-27: 推論パイプラインとランダムシード選択ガイドを追加（Learning Curve実験完了後）
- 2026-04-14: 過学習（Overfitting）の基礎知識を追加（機械学習基礎・Issue #6の実例付き）
- 2026-04-14: NaN（欠損データ）の基礎知識を追加（機械学習基礎）
- 2026-04-09: Train/Val/Test分割の基礎知識を追加（機械学習基礎）
- 2026-04-09: DistilBERTファインチューニングベンチマーク結果を追加（Issue #6準備）
- 2026-04-08: 感情分析精度検証レポート（Issue #5）を追加
- 2026-04-01: Wiki初期化、GPU関連ドキュメント・言語選択分析を移行
- 2026-04-01: ゲームレビューデータセット比較を追加

</details>
