# 届かなかったメッセージ

watch-web から送ったメッセージは Queued で会話に出て、セッションのプロセスが読むと You に変わる。読む前にプロセスが終わると You · Queued のまま残り、送れたのか、待てば届くのかが分からなかった。終わったセッションへの送信はサーバーが断るので、待っても届かない。サーバーはこのメッセージに undelivered: true を返すようにする。

## 案

会話での見せ方:

- A: 名前の行を You · Not delivered · 14:31 にして Not delivered だけ赤くし、吹き出しの下の右寄せに Resend と Discard を置く。
- B: 吹き出しの下に赤い枠の帯をつなげ、Not delivered. The session exited before it read this message. と Resend、Discard を帯に置く。名前の行から Queued を消す。
- C: 吹き出しを会話から消して文を入力欄に戻し、会話には Your message was not delivered の 1 行だけ残す。送り直しは入力欄からの普通の送信にする。

終わったセッションでの Resend:

- A: 帯のボタンを Resume and resend にし、1 回押すと再開してから同じ文を送る。押したあとは帯が Resending… になる。
- B: 終わっている間は帯に Resume the session to resend it. と Discard だけ出し、下の帯の Resume で再開してから Resend を出す。

2 件以上届かなかったとき:

- A: 届かなかったメッセージごとに帯と Resend / Discard を付ける。
- B: 前の吹き出しには帯を付けず、最後の 1 件の下に 2 messages were not delivered. と Resend 2 / Discard 2 (終わったセッションでは Resume and resend 2) をまとめて置く。送り直すときは送った順に送る。

## 採用した案

会話での見せ方は B (赤い帯)、終わったセッションでの Resend は A (Resume and resend の 1 回で送り直す)、2 件以上は B (最後の 1 件の下にまとめる)。

## 理由

- 赤い帯なら、何が起きたかとどうするかを 1 か所で読め、遠くからでも目に入る。名前の行の Not delivered は文字が小さく、赤でも見落としやすい。文を入力欄に戻す案は、終わっている間は文が見えず、入力欄の書きかけとぶつかり、Resend のボタンがないので送り直せることに気づきにくい。
- Resume and resend なら 1 回押すだけで済み、下の帯の Resume を押してから帯まで戻ってくる手間がない。
- プロセスが終わると待っていたメッセージは全部届かないので、まとめて扱うのが普通の場面に合い、帯が 1 つで画面が静かになる。1 件ずつ帯を付けると同じ帯が続いて画面が赤くなり、両方送るには再開を待って 2 回押すことになる。1 件だけ消すことはできなくなる。
