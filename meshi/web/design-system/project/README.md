# meshi

画面幅が 768px 以下のときは下部ナビゲーションと記録ボタン、それより広いときは左に幅 236px のサイドバーを表示します。本文は最大 720px です。食事の記録シートは狭い画面では下端に、広い画面では中央に置きます。

[画面の実装](https://github.com/fohte/meshi/tree/cddb76412d96b5c496b6e34447b50c0f1732b187/web/src) に合わせた静的な部品です。表示データは架空です。共通部品の定義は ui/design-system にあります。画面では components/bundle.css を読み込みます。

- WeightOutlookCard (体重の見通し)
- NutritionSummary (栄養の集計)
- HistoryTabs (履歴タブ)
- BodyWeightOutlookChart (体重の推移)
- StockCountForm (棚卸し)
- GoalWeightSection (目標体重)
- Sidebar (サイドバー)
- BottomNavigation (下部ナビゲーション)
