# ⌘K のコマンド、pane の見出し、Activity の件数、vibe の説明文

実装と図が食い違っていた 5 つの箇所を、1 つずつ決める。

## 案

⌘K を開いた直後に、Restart all などの 3 つも出すか:

- current: 今のまま、5 つとも出す
- New session と Close all done だけにする

⌘K のコマンドに、1 行の説明を出すか:

- current: 今のまま、名前だけを出す
- 名前の下に説明を出す

Pane の見出しに、tmux の場所をどう出すか:

- current: 今のまま
- 番号は必ず残し、名前は 1 回だけ出す
- 名前をなくし、window 3 · pane 0 と出す

Activity のボタンに、終わった操作の件数を出すか:

- current: 今のまま、灰色の数を出す
- 数を出さない

vibe mode の説明文:

- current: Its child sessions launched with --vibe inherit it.
- Child sessions it launches while vibe mode is on inherit it.
- Child sessions it launches inherit it.

## 採用した案

- ⌘K を開いた直後の COMMANDS には、5 つとも出す。
- コマンドは、名前の下に 1 行の説明を出す。入力して探したときと Commands のタブも同じにする。
- pane の見出しは、`:3.0` のような番号を必ず残し、session 名は 1 回だけ出す。幅が足りないときは session 名を省略する。
- Activity は、実行中と失敗だけに数を出す。
- vibe mode の説明文は「Child sessions it launches while vibe mode is on inherit it.」にする。

## 理由

- ⌘K の 5 つは、名前を覚えていなくてもスクロールすれば見つかる。説明があると、押す前に何が起きるか分かる。
- pane の番号が切れると、どの window と pane の画面か分からない。
- Activity に数が出ていれば、実行中か失敗した操作があると分かる。
- vibe mode を引き継ぐ条件は起動時に vibe mode がオンかどうかで、`--vibe` を付けたかどうかではない。
