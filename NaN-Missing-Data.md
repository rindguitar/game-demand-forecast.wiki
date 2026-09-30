# NaN（欠損データ）とは

**NaN ＝ "Not a Number"**。データの中で**値が存在しない・欠けている**ことを表す特別な印。

## たとえ：成績表の空欄

```
名前, 数学, 英語, 理科
太郎, 85, 90, 78
花子, 92, NaN, 88   ← 英語を欠席＝点数が存在しない
次郎, 78, 82, 95
```

花子さんの英語が「空欄」＝NaN。Steamレビューでも、ラベルは付いているのに**本文だけが空っぽ**、という形で現れる。

## なぜ発生するのか
- レビュー本文が空（ユーザーが本文なしで投稿／APIが空で返す）
- ユーザーやSteamが後から本文を削除（ラベル等は残る）
- 通信エラー・タイムアウトで本文だけ取得失敗

## 見つけ方（pandas）
```python
df['review_text'].isna().sum()   # NaNの件数
df.isna().sum()                  # 各列のNaN件数
```

## なぜ除去（または補完）が必要か
感情分析モデルは**文字列**を受け取る前提。NaNは文字列ではないので、そのまま渡すとエラーで学習が止まる。
```python
model(NaN)   # ValueError: text input must be of type str ...
```

対処は2通り：**除去**（`df.dropna(subset=['review_text'])`）か、**補完**（別の値で埋める）。テキスト本文の場合は埋めても意味がないので、普通は除去する。

## 除去の影響：少量なら無視できる
このプロジェクトでは5000件中NaNは9件（0.18%）→ 除去して4984件。統計的に無視できる量で、最終精度にも影響なし（[Issue #6](https://github.com/rindguitar/game-demand-forecast/issues/6)）。

ただし**大量にNaNがある場合は別**（例：10%）。「なぜ多いのか」を疑うべきサインで、収集スクリプトのバグやデータソース側の問題を調査する。

## 他の言語での呼び名
「値がない」概念は言語ごとに名前が違う：

| 言語 | 表現 |
|---|---|
| Python/pandas | `NaN` / `np.nan` |
| SQL | `NULL` |
| JavaScript | `null` / `undefined` |
| R | `NA` |
| Excel | `#N/A` |

## 関連ページ
- [[Train/Val/Test分割|Train-Val-Test-Split]]
- **[黙って既定値に戻る](Silent-Fallback)** - 「無い」を0で埋めると、測り忘れが見えなくなる
- [Pandas: Working with missing data](https://pandas.pydata.org/docs/user_guide/missing_data.html)
