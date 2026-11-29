# PR draft の書き換え

状況パネルの Review タブで PR draft を開いている間にエージェントがファイルを書き換えても、パネルは開いたときの内容のままだった。Create PR や Save は開いたときの revision を送るので 409 になり、toast は Create PR failed / Conflict だけで、何が変わったのか、自分の入力がどうなるのか、次に何をすればいいのかが分からなかった。

開いている draft をエージェントが書き換えたとき、編集中の食い違いをどう見せて、どう解決するか:

- A: ファイルが変わると、パネルの上に黄色の帯 (Updated by the agent at 14:20 · your edits are kept と Compare) を出す。Compare でパネルの中身を差分にし、下に Use latest and re-edit と Keep my version を出す。Use latest and re-edit の後は、上に自分の編集を並べて 1 つずつ Copy できる。
- B: 編集中は何も出さない。Create PR か Save を押して 409 を受けたら、パネルの上のダイアログで差分と Use latest and re-edit / Keep my version / Cancel を出す。Use latest and re-edit の後は、footer の上に Your previous version is kept を残し、Show で全文を見て Copy all でまとめてコピーする。
- C: ファイルが変わると、パネルを Your version と Latest の 2 列に自動で分け (iPhone は上のタブで切り替え)、変わった行に色を付ける。左の列は分かれた後も編集でき、下に 2 つの選択肢を出す。Use latest and re-edit の後は右の列が編集になり、左に前の内容が残る。

3 案で共通の決まり:

- パネルで打った内容は、黙って上書きも破棄もしない。
- 未保存の編集がなければ、新しいファイルと revision に自動で切り替え、見出しの下に Updated to the agent’s latest · 14:20 と小さく出す。切り替わった後の Create PR は 409 にならない。
- 409 の toast は、題名で PR を作らなかったことと理由 (Did not create PR · draft was rewritten) を言い、本文で開いた後に書き換えられたこと、入力はパネルに残っていること、比べて選んでから PR を作ることを書く。Compare で差分を開き、閉じるまで残す。

## 採用した案

A。

帯を無視して Create PR を押したときも黙って失敗させず、409 の toast を出し、その Compare でパネルの中の同じ差分を開く。

## 理由

- 書き換えられたときにすぐ気づける。B は押すまで気づかず、古い内容のまま編集を続けてしまう。
- 差分を見るかどうかとその時機を自分で決められ、編集を止めずに済む。C は編集中に急にレイアウトが変わり、640px のパネルを 2 列にすると折り返しが増え、iPhone では片方ずつしか見えない。
- Use latest and re-edit の後も、自分が変えたところだけを 1 つずつコピーできる。B は全文をまとめてコピーするので、必要なところを探して貼り直す手間がある。
- 差分を見ている間は編集できないが、Back to editing ですぐ戻れる。
