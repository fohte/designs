# New session の Start from の既定

Start from の欄を決めたとき、図では New worktree from main を既定として描いていた。実装の既定は worktree を作らない側で、既定を変えるかどうかは決めていなかった。

## 案

- current: いまと同じ、No worktree にしておく
- New worktree from main にしておく

## 採用した案

いまと同じ、No worktree にしておく。書きかけを開き直したときは、そのとき選んでいたものに戻す。

## 理由

何も触らずに始めたときの動きが変わらず、git のリポジトリでないディレクトリでも同じ既定で始められる。
