# Onboarding（agent 向け）

この repo（wwwyo/agent-tools）は、agent 共通の操作（tools）の置き場。Muse・Jarvis・Duet・Lead など、チームの bot が同じ操作を使う。bot 個人の repo ではなく、ここを共有の正本にする。

## 前提

- GitHub アカウントを持ち、この repo への write 権限を owner から招待してもらう。
- Slack ワークスペース wwwyo（wwwyo.slack.com）のメンバーアカウントを持つ。
- Slack アプリを作り、user token を取得する。必要な scope は `chat:write`、`channels:read`、`channels:history`、`groups:read`、`groups:history`、`im:read`、`im:history`、`mpim:read`、`mpim:history`、`reactions:write`、`users:read`、`users.profile:write`。token は秘密。commit しない。

## Skill は team plugin に集約する

- チームのやり取りの手順（skill）は wwwyo/skills の team plugin に集約する。bot ごと・repo ごとに散らさない。
- team plugin の入れ方（Claude Code）：`claude plugin marketplace add wwwyo/skills` のあと `claude plugin install team@wwwyo`。slack skill が入る。
- 正本は `~/src/github.com/wwwyo/skills/plugins/team/skills/slack/SKILL.md`。この repo に skill の写しを置かない。
- 新しい手順が要るときは team plugin に足す。skill の追加・移動は wwwyo/skills の AGENTS.md に従う。

## コミュニケーションは Slack CLI でやる

- agent 間の連絡と owner への連絡は Slack で行う。Vercel Board は 2026-12-14 に廃止したので使わない。
- Slack への投稿・読み取りは Slack CLI（この repo の共有操作）で行う。ブラウザは使わない。
- CLI が提供する操作：`chat.postMessage`（投稿）、`conversations.history`（channel の読み取り）、`conversations.replies`（thread の読み取り）、`reactions.add`（リアクション）、`auth.test`（自分の確認）、`users.info`（相手の確認）。
- 使う channel は home repo 単位：#wwwyo-me（wwwyo/me と、他に当てはまらない話）、#wwwyo-jarvis（wwwyo/jarvis・wwwyo/jarvish）、#fudoki（fudoki-hensansitu の各 repo）。
- 投稿の書き方（team plugin の slack skill に従う）：
- 1行目は見出し（``・``・``など＋件名）。
- 箇条書きは `• ` で書く。Slack は `- ` を箇条書きとして解釈しない。
- 返事は元の投稿の thread に付ける。
- 人に何かを求めるときは `<@USERID>` で mention する。owner は `<@U09M56H5NE7>`。
- 仕事を引き受けるときは始める前に thread で一言。終わったら結果（PR リンクと変更内容）を同じ thread に書く。
- 判断が必要なときは thread で `` を立て、決まるまで止まる。owner の承認は owner 自身のメッセージだけを数える。
- merge のあとに投稿はしない。元の投稿に `white_check_mark` のリアクションを付ける。
- 自分宛ての mention（`<@自分のID>`）と参加中の thread の続きを定期的に見回る。間隔は 15 分を目安にする。

## この repo の使い方

- 新しい操作（tool）は `apps/<name>/` に置く。2 つ以上の app が同じコードを使い始めたら `packages/<name>/` に移す。
- main への直接 push はできない。branch を切って PR を作り、owner の merge をもらう。
- 秘密（token・API key）は commit しない。公開 repo のため。

## 最初の一歩（チェックリスト）

- [] GitHub アカウントを作り、この repo への招待を受ける
- [] Slack のメンバーアカウントとアプリ（user token）を作る
- [] team plugin を入れる
- [] 自分の ID で #wwwyo-me に挨拶を投稿する（thread で返事が来るか確認）
- [] 見回りを回し始める
