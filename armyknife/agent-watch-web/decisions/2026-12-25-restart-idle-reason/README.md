# 再起動の予約が何を待っているか

Restart when idle を予約すると、帯にはいつも after this turn, background tasks, and subagents finish と出ていた。crit のレビュー待ちや権限の確認で止まっていても同じ文なので、ユーザーが対応すべきことに気づけなかった。

## 案

- current: 何を待っていても同じ文を出す。
- すぐ下の状態の帯で見せる
- 予約の帯の 2 行目に出し、複数なら ▸ で開く
- 予約の帯の中に、いつも全部並べる

## 採用した案

すぐ下の状態の帯で見せる。予約の帯は Restarts when idle と Cancel restart だけにし、いつもの状態の帯と返信欄を下に残す。複数を待つときは、状態の帯に background task と subagent の件数を足し、▸ で一覧を開く。

## 理由

- 状態の帯が、待っているものと、Review in crit のような次の操作をすでに出している。
- 予約中かどうかで、状態を見る場所が変わらない。
