# Restart all で最新モデルに更新する

⌘K の Restart all は、起動中のセッションを同じモデルのまま再起動する。新しいモデルが出たときに、Claude Code のセッションをまとめて同じ系統の最新モデル (Opus なら Opus、Sonnet なら Sonnet) に更新できるようにしたい。停止中のセッションは起動せず、次に再開したときに変わる。この違いを、実行する前に確認ダイアログで分かるようにする。

## 案

- current: 今の実装。Engine の選択と件数だけを出す。
- A 説明文: チェックの下に、起動中と停止中のセッションに起きることを文で書く。
- B 内訳の表: チェックの下に、起動中の Claude Code、起動中の Codex、停止中の Claude Code の件数と、それぞれに起きることを表で出す。

## 採用した案

B 内訳の表。

- チェックは Update to the latest model とし、既定はオフにする。モデルは選ばせない。
- オンにすると、起動中の Claude Code の行は Restart now on the latest model、停止中の Claude Code の行は Stay stopped. Latest model the next time they resume に変わる。変わる行だけを白い文字にする。Codex の行は変わらない。
- Engine が Codex のときは、チェックを外した見た目で選べなくし、Not available for Codex. と理由を出す。別の Engine に戻すと、元のオン / オフに戻る。
- 起動中の対象が 0 件でも、オンで停止中の対象があれば実行できる。何も止めないので、赤いボタンの代わりに枠だけの Update 8 stopped を出す。オフのときは今と同じく実行できない。

## 理由

更新の起き方は、起動中の Claude Code、起動中の Codex、停止中の Claude Code で違う。表なら、どのセッションに何が起きるかを件数と一緒に行ごとに確かめられ、オン / オフや Engine を変えたときに変わる行も分かる。
