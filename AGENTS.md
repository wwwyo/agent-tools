# agent-tools

agent 共通の操作（tools）を入れる monorepo。Muse だけでなく、チームの bot が同じ操作を使う。新しい操作は、新しい repo を立てずにここへ足す。

## ディレクトリ構造

```
agent-tools/
├── apps/<name>/       デプロイするもの（API・bot）。1 つ 1 dir
├── packages/<name>/   apps で共有するコード。共有が出たら作る
└── .github/           Dependabot の設定
```

- 新しく作るものは `apps/<name>/` に dir を切る。2 つ以上の app が同じコードを使い始めたら `packages/<name>/` に移す
- workspace は root の `package.json` の `workspaces`（`apps/*`・`packages/*`）

## セットアップ

ツールは mise で管理している。

```bash
mise install
bun install
bun run lint
bun fmt --no-script --check
```

- 依存は `bunfig.toml` で exact pin と 7 日の cooldown がかかる。`bun add` でそのまま入れる
- 秘密は commit しない。公開 repo のため

## 技術スタック

Bun・TypeScript、Bun workspaces、lint は oxlint、format は `bun fmt`。Cloudflare Workers に載せる app はフレームワークに void を使う（void の使い方は void skill）。
