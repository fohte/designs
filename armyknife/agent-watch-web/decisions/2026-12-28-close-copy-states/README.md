# To-do、Stopped、Done のセッションを閉じるときの確認

閉じる確認に、To-do を待っているセッションと、何も聞かずに止まったセッション (Stopped) の文がなく、どちらも返事待ちの文が出る。Later にした to-do が残る Done のセッションは、Close を押しても何も起きない。終わっていない子セッションがある Done のセッションにも、返事待ちの文が出る。

## 案

### Later にした to-do が残る Done のセッションを閉じるとき、何を出すか

- current: Close を押しても何も起きない
- 全部の題名を並べる: 1 件目はすぐ出し、2 件目から先は読み込むあいだ灰色の仮の行を出す。
- 最初の題名と、残りの件数を出す: 題名の下に and 2 more と書く。
- 件数だけを文で出す

### To-do を待っているセッションを閉じるときの文

- current: It is waiting for your next message. と出す
- 題名を出し、取り下げることも書く
- 取り下げることを文で書く: 題名は出さない。
- Proposal の確認と同じ書き方にする: 取り下げることも書かない。

### Stopped のセッションを閉じるときの文

- 何も聞かずに止まったと書く: 見出しは Close this session?、本文は It stopped without asking you anything. Closing ends the session. にする。
- 見出しで、止まった理由を確かめたか聞く: 見出しを Close without checking why it stopped? にする。
- current: 文は今のまま、印と名前だけ Stopped にする

### 子セッションが残っているとき、子をどうするかの選び方

- 閉じ方をボタンで選ぶ: Cancel、Close all、Close only this one を並べる。Enter は Close only this one を押す。
- current: 閉じ方を選んでから Close session を押す

## 採用した案

- Done に残る to-do は、全部の題名を並べる。
- To-do を待っているセッションは、題名を出し、取り下げることも書く。
- Stopped は、何も聞かずに止まったと書く。
- 子セッションは、閉じ方をボタンで選ぶ。

`2026-11-28-ended-todo` の「Close の確認には取り下げの件数も一覧も足さない」は、to-do についてはこの決定で置き換える。Proposal の確認には、取り下げのことを足さないままにする。

## 理由

閉じると何がなくなるのかを、押す前に全部確かめられる。子の閉じ方は 1 回押すだけで選べ、Enter を押しても子は閉じない。
