# タスクが残っているセッションを閉じるときの確認

本体が止まっていて background task か subagent が残っているセッションを閉じると、残っているものも止まる。今の確認は It is working now. とだけ出し、何が止まるのかが分からない。確認に何を書くかを決める。

## 案

最初の 3 案は、どれも採用しなかった。ユーザーのコメントは「なんの background task がのこってるかとかかかないとだめじゃね」。

- current: 今のままの文にする
- 残っているものの種類を書く
- 残っているものの名前を書く: 1 つ目の名前と、残りの数を書く。

残っているものを全部出す案を作り直した。

- 種類ごとに見出しを付けて並べる: 枠の中に Background tasks (2) と Subagents (1) の見出しを置き、名前と経過時間を 1 行ずつ並べる。
- 見出しなしで並べる: 種類を分けずに 1 つの一覧にする。
- 文の中に全部の名前を書く: 名前をコンマでつないで文に入れる。

## 採用した案

種類ごとに見出しを付けて並べる。

- 見出しとボタンは Stop and close this session? と Stop and close のまま変えない。
- 本文は These are still running. Closing stops them and ends the session. にする。1 つだけなら This is still running. Closing stops it and ends the session. にする。
- 長い名前は折り返す。多いときは枠の中でスクロールする。

## 理由

閉じると何が止まるのかを、押す前に全部確かめられる。
