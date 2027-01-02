# タスク詳細の行の操作の置き場所

待ち、blocker、GitHub のリンク、page、チェックリスト、session の行に `···` を置いたが、中身が決まっていなかった。名前のないチェックリスト、既存のタスクを subtask にする入口、tag を押したときの動きも一緒に決めた。

## 案

- 行の操作をすべて `···` に集める。
- いまのアプリと同じ場所に置く。× や通知のボタンを行に直接出し、page は行の中で開く。

## 採用した案

`···` に集める。

- 待ち: `edit` と `delete…`。`edit` では、本文と follow up の日付をダイアログで直す。
- タスクの blocker: `remove blocker`。
- GitHub の blocker: `Notify on` の 4 つと `remove blocker`。`until reply` の待ちが付いていれば、先頭に待ちの `edit` を入れる。待ちをやめるときは、行の `until closed` に切り替える。
- GitHub のリンク: `Notify on` の 4 つと `unlink`。返事を待っている PR には、待ちの `edit` と `delete…` も入れる。
- page: `edit` と `delete…`。行を押すと、中で開かずに page の画面へ移り、読む状態で開く。`edit` でも同じ画面へ移り、Markdown は編集中、HTML は `Source` で開く。
- チェックリスト: `rename`、`move up`、`move down`、`delete…`。名前がなければ `rename` を `add name` にし、件数の横に `···` を置く。スマホでは、そのために件数の行を足す。
- session: `rename`。開くボタンは `···` の左に残す。
- subtask: 行に `···` は付けない。既存のタスクは `+` の行の `existing task` から足す。
- tag: 押すと、その tag で絞った一覧へ移る。足すときと外すときは、右端の鉛筆を押す。
- 名前の入力: その場で 1 行の入力欄になり、Enter を押すか外を押すと保存する。

## 理由

- どの行も同じ場所から操作でき、スマホで押し間違えにくい。
- × を直接置くと、確認なしで消えるうえ、押す場所と動きが行の種類ごとに変わる。
- 待ちや blocker を外すには 2 回押すことになり、page の中身はタスクの画面のままでは見られなくなる。
