# persistent な role の状態と work type の切り替え

`persistent: true` の role では、compact のあと、resume のとき、Skill が変わったとき、外から role が変わったときに、armyknife が hook でその role の最新の SKILL.md を注入する。会話の画面では、この注入の状態を確かめられず、work type も変えられない。普段は目立たず、次の hook を待っているときとエラーのときだけ気づける形で状態を出し、会話の画面から work type を変えられるようにしたい。

## 案

- current: 今の実装。会話の画面に role を出さない。
- ヘッダーの chip: Vibe の隣に role の chip を置き、押すと状態と work type の一覧のポップオーバーを開く。iPhone は ⋯ の Role からシートを開く。
- status panel の Role タブ: 状況パネルにタブを足す。ヘッダーには何も出さず、待ちやエラーのときだけ状況パネルのボタンに点を付ける。
- 入力欄の下の行: 返信欄の下のモデル名などの行の先頭に role を出し、押すと状態と work type の一覧を開く。

## 採用した案

入力欄の下の行で状態を出し、work type は PC も iPhone も ⋯ のメニューから変える。

- 行には、ピンのアイコンと role 名を出す。最新を注入済みなら名前だけ、次の hook を待つ間は黄色の update pending、分割で配信中は delivering 1/2、注入に失敗したら赤の injection failed を足す。role のないセッションは何も出さない。
- 行の role を押すと状態だけを開く (PC は上向きのポップオーバー、iPhone は下からのシート)。persistent かどうか、SKILL.md のパス、注入したバージョンと時刻、待っているときは新しいバージョン、失敗したときはエラーの中身を出す。
- ⋯ の Work type (PC は先頭、iPhone は Vibe mode の下) で、状態の下にそのセッションの repo の work type を並べる。persistent なものにはピンの印を付け、Applies at the next hook と添える。Clear role で role を外す。

## 理由

状態は、モデル名や context と同じ「このセッションの設定」なので、同じ行にまとめると見出しの幅を使わずに済む。普段は名前だけになり、待ちとエラーのときだけ色の付いた文字が増える。

work type を変える操作はたまにしか使わないので、Later や Restart session… と同じく ⋯ のメニューに置く。行の小さな文字を押して設定を変える形にすると、押せる場所だと気づきにくい。
