# subagent だけが残っているときの状態の帯

ターンが終わって subagent だけがまだ動いているとき、状態の帯は Background tasks (1) と出していた。再起動の予約中は background task と subagent を別に数えるので、subagent だけのときの呼び方を決める必要があった。

## 案

- current: 予約中もふだんも Background tasks (1) と出す。
- 予約中もふだんも Subagents と出す
- 予約中だけ Subagents と出す
- 今のまま Background tasks と出す

## 採用した案

予約中もふだんも Subagents と出す。後ろに最初の 1 つの名前と経過時間を続け、2 つ以上なら件数を増やす。

## 理由

- 何が動いているのかが正しく伝わる。
- 予約してもしなくても、同じ状態なら同じ表示になる。
