# T-Rader

画面はダークテーマです。株価の上昇に赤、下落に青を使います。ポートフォリオの補助列は 360px、ノート詳細の補助列は 340px です。

[画面の実装](https://github.com/fohte/t-rader/tree/13d9d9ffddd46f39e3d740d3b7cc2ed72bfe68f8/frontend/src) に合わせた静的な部品です。表示データは架空です。共通部品の定義は ui/design-system にあります。画面では components/bundle.css を読み込みます。

- AppHeader (ヘッダー)
- Positions (保有銘柄)
- RecentTrades (直近の取引)
- RecentNotes (最近のノート)
- RecentRuns (直近の実行)
- NoteTabs (ノートとアノテーション)
- StockTabs (銘柄情報)
- StrategyTabs (戦略設定)
- Footer (フッター)
- ChatButton (チャット起動)
