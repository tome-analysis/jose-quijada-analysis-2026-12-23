# Jose Quijada MLB投球分析（2019〜2025年）

2019年から2025年までMLBでプレーしたホセ・キハダの投球内容を、データで読み解いた分析です。

📝 解説記事（note）：https://note.com/tome_baseball/n/n521e3be5f7cb

## 分析の問い

- キハダは、MLBでどのような投手だったのか？
- どの球種を中心に投球を組み立てていたのか？
- 球種ごとの球速や空振り率には、どのような特徴があったのか？
- 打者にコンタクトされた際、打球の強さにはどのような傾向があったのか？

## 使用データ

| データ | 出典 | 内容 |
|---|---|---|
| reference | Baseball Reference | 年間の投手成績（G、IP、W、L、SV、ERA、SO、BBなど） |
| savant | Baseball Savant（Statcast） | 年間の投球・打球関連指標（球速、平均打球速度、Hard-Hit%、Barrel%など） |
| pitch_data | Baseball Savant（Statcast） | 年度別・球種別の投球数や平均球速など |

- 対象期間：2019年〜2025年レギュラーシーズン
- 取得日：2026年12月12日～18日
- Baseball Reference、Baseball SavantからCSVをダウンロードして使用しています。

## 使用技術

- Python（pandas、sqlite3）
- SQLite
- Google Colab
- Tableau

## 分析の流れ

1. Baseball Reference、Baseball SavantからCSVデータを取得する
2. pandasでCSVを読み込む
3. sqlite3でデータベース（`jose_quijada.db`）に登録する
4. SQLで必要な指標を抽出・集計する（`SELECT`、`GROUP BY`、計算式など）
5. pandasでデータを整形し、年度別・球種別の分析用データを作成する
6. Tableauを使用して、球種使用割合・球種別空振り率・年度別平均打球速度などを可視化する

## ファイル構成

| ファイル | 内容 |
|---|---|
| jose_quijada_analysis.ipynb | データの読み込み、DB登録、SQL抽出、集計・整形などの分析一式 |
| jose_quijada_data_reference.csv | Baseball Referenceから取得した年度別投手成績 |
| savant_2019_jose_quijada(pitch type).csv 〜 savant_2025_jose_quijada(pitch type).csv | Baseball Savantから取得した年度別・球種別データ |
| savant_jose_quijada.csv | Baseball Savantから取得した投球・打球関連データ |
| jose_quijada_whiff_rate.csv | 球種別の空振り率を集計したデータ |
| jose_quijada_exit_velocity.csv | 年度別の平均打球速度を集計したデータ |

## 実行方法

1. 使用するCSVファイルを、ノートブックと同じ場所（Colabの作業フォルダ）に置く
2. 分析用NotebookをGoogle Colabで開く
3. 上から順にセルを実行する
4. 必要に応じて出力したCSVをTableauに接続し、グラフを作成する

## 注意点・限界

- 年度によって登板数や投球数が異なるため、数値を比較する際にはサンプルサイズに注意が必要です。
- 球種別の空振り率はスイング数を分母として算出しており、投球数に対する割合ではありません。
- 投球数が極端に少ない球種については、比較対象から除外しています。
- 平均打球速度は、相手打者がキハダの投球を打ち返した際の打球速度を集計したものです。
- 2025年は打球数が非常に少ないため、平均打球速度の解釈には特に注意が必要です。
- 平均打球速度だけで投手の良し悪しを判断することはできません。
- 本分析では統計的な検定や高度なモデル構築は行っておらず、主に基本的な集計・比較を行っています。
- 数値や解釈に誤りが含まれる可能性があります。

## 今後の改善予定

- 球種ごとの空振り率や被打球傾向をさらに細かく分析する
- 球種別の被打球速度や打球角度などを組み合わせた分析を追加する
- MLB平均や同じタイプのリリーフ投手との比較を追加する
- より多くのStatcast指標を活用し、投球内容と実際の成績の関係を深掘りする
- Tableauでのデータ可視化や分析手法をさらに改善する
