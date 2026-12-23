# PR の approve を待つ条件の選び方

`Until something else is done…` で PR を選ぶと、merge されるまで待つことしかできない。approve されたら続きを進めたいときにも使えるよう、merged と approved のどちらを待つかを選ぶ場所を決める。

## 案

- current: 条件は選べず、merged だけを待つ。
- 下の文の「merged」を押して選ぶ: `Waits until PR #2051 is merged` の merged を押し、merged か approved かを選ぶ。
- チップの中の文字を押して選ぶ: 入力のチップの中に条件を書き、押して選ぶ。
- 選んだ PR の行で切り替える: 一覧の PR の行に merged と approved の切り替えを出す。

## 採用した案

下の文の「merged」を押して選ぶ。最初は merged で、PR ごとに選ぶ。issue と tq task は閉じるまで待つだけなので選ばない。

どの案でも、approve を待つ間の Later の枠は `Waiting for approval`、再開したときの会話の線は `was approved · resumed` とする。approve される前に merge されたときも、待つのをやめて再開する。

## 理由

何を待つかの文をそのまま読み、違うところだけを押して変えられる。merge を待つだけなら、操作はこれまでと変わらない。
