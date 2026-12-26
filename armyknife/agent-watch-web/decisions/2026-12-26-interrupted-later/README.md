# Later (until done) の会話で、送った指示を自分で中断したあと、どこに出すか

PR の merge などを待つ会話を Later に入れたあと、追加の指示を送って途中で中断すると、待つものが残っていても Needs action に出たままになる。中断せずにターンが終わったときは Later に戻る。

## 案

- current: 今のまま、Needs action に出す
- Later に戻す

## 採用した案

Later に戻す。答えていない Proposal、To-do、許可待ちが新しくあれば、Needs action に出す。

## 理由

自分で止めた会話が Needs action に残らず、中断したときと普通に終わったときの動きが同じになる。
