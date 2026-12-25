# Codex で取り消せない Queued の Cancel をどうするか

Queued の名前の行には Send now と Cancel を並べると決めたが、Codex には、送ったメッセージを 1 件だけ取り消す命令がなかった。Claude Code では、今の作業を続けたまま 1 件ずつ取り消せる。

## 案

- current: Send now と Cancel を並べる。Codex では Cancel が効かない。
- Cancel を出さず、Send now だけにする
- Cancel and stop にして、今の作業も止める
- Cancel を薄く出し、押すと理由を出す

## 採用した案

Cancel を出さず、Send now だけにする。Codex の Queued だけに当てはめ、Sends when idle の Cancel は Codex でも出す。

## 理由

- 押せるボタンだけが並ぶ。
- 取り消すだけのつもりで、今の作業まで止めてしまうことがない。
