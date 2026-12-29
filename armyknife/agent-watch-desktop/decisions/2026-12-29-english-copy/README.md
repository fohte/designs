# Mac アプリに残っていた日本語

watch-web の画面は英語なのに、それを開く Mac アプリが出す文は日本語になっている。

## 案

- 同じ内容のまま英語にする
- 短い英語にして、文を減らす
- current: 今のまま、日本語にする

## 採用した案

同じ内容のまま英語にする。形、配置、色は変えない。

| 場所                           | 今の文                                                                                        | 英語の文                                                                    |
| ------------------------------ | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| つながるまでの画面の窓の題名   | Agent Watch に接続中                                                                          | Connecting to Agent Watch                                                   |
| つながるまでの画面の見出し     | watch-web に接続できません                                                                    | Cannot connect to watch-web                                                 |
| つながるまでの画面の 1 段落目  | サーバーの起動を確認しています。接続できると自動で表示します。                                | Waiting for the server. watch-web opens here once it responds.              |
| つながるまでの画面の 2 段落目  | サーバーが停止している場合は、ターミナルで `a agent watch-web --no-open` を実行してください。 | If the server has stopped, run `a agent watch-web --no-open` in a terminal. |
| 書きかけがあるときの確認の題名 | 送信していないメッセージがあります                                                            | You have an unsent message                                                  |
| 書きかけがあるときの確認の本文 | 破棄して続行しますか                                                                          | Discard it and continue?                                                    |
| 同じ確認の、残すボタン         | 編集を続ける                                                                                  | Keep editing                                                                |
| 同じ確認の、捨てるボタン       | 破棄して続行 (終了するときは 破棄して終了)                                                    | Discard and continue (終了するときは Discard and quit)                      |
| 接続先が URL でないとき        | AGENT_WATCH_URL は有効な URL である必要があります                                             | AGENT_WATCH_URL must be a valid URL                                         |
| 接続先がこの Mac でないとき    | AGENT_WATCH_URL は localhost または 127.0.0.1 の http URL のみ指定できます                    | AGENT_WATCH_URL must be an http URL on localhost or 127.0.0.1               |
| 新しいバージョンを入れた通知   | 新しいバージョンをインストールしました。Agent Watch を終了して開き直してください。            | A new version is installed. Quit and reopen Agent Watch.                    |
| ビルドしたアプリがないとき     | ビルドした Agent Watch.app が release/ に見つかりません                                       | Built Agent Watch.app was not found in release/                             |

## 理由

watch-web と言葉が揃い、何が起きていて次に何をすればよいかは今と同じだけ分かる。短くすると、コマンドをいつ打てばよいのかと、つながると自動で開くことが書かれなくなる。
