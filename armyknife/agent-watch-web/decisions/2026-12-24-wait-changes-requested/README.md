# approve 待ちに changes requested が付いたときの文言

Later で PR の approve か merge を待っているセッションは、changes requested が付いても待ち続ける。付いた時点で待つのをやめて自動で再開するようにするので、そのときの会話の線、トーストと Activity、Inbox の行の文言を決める。

## 案

文言:

- current: changes requested が付いても、Waiting for approval のまま待ち続ける。
- 「Changes requested on PR」を先に書く
- 「PR had changes requested」と approve と同じ順に書く
- 「PR was not approved」と結果を書く: 会話の線と Inbox の行には changes requested も続ける。

トーストと Activity の印:

- current: ほかの再開と同じ緑の ✓。
- changes requested を黄色の ± で示す
- 再開したことを灰色の ▷ で示す
- 動き始めたことを青い点で示す

## 採用した案

「PR was not approved」と結果を書く。印は ± にし、ユーザーのコメントに従って黄色ではなく赤にする。

## 理由

approve を待っていた結果がそのまま分かる。not approved に緑の ✓ は合わない。± は GitHub の changes requested と同じ形で、赤も GitHub と同じ色になる。

セッションは自動で続きを始めるので失敗としては扱わず、会話の線は赤くせず、トーストは自動で消す。merge を待っていたときも同じ文言にするため、待っていたものとは少しずれる。
