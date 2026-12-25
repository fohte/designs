# Queued が 2 件以上あるときの Send now をどう出すか

Claude Code では、どの Queued の Send now を押しても、並んでいる Queued が全部まとめて読まれる。1 件だけを先に読ませることはできない。

## 案

- current: どれにも Send now を出す。
- 最後の 1 件だけに Send all 3 now を出す
- どれにも Send all 3 now を出す
- どれにも Send now を出す (決まっている図のまま)

## 採用した案

最後の 1 件だけに Send all 3 now を出す。数は並んでいる Queued の件数で、1 件だけのときは Send now にする。Codex も同じ動きに揃える。

## 理由

- 全部まとめて送ることが、押す前に分かる。
- 同じ動きのボタンが並ばない。
