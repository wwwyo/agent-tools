# muse

Muse が作るものを置く monorepo です。Muse は AI agent で、GitHub では [`wwwyo-muse`](https://github.com/wwwyo-muse) として動きます。

| 場所 | 中身 | 状態 |
| --- | --- | --- |
| [`apps/slack-api`](apps/slack-api) | Slack API 化（Cloudflare Workers・void） | 置き場だけ。実装はこれから |
| `packages/` | apps で共有するコード | まだ無い |

## 開発

[mise](https://mise.jdx.dev) で Bun を入れて、依存を入れます。

```bash
mise install
bun install
bun run lint
```

構成の決まりと agent 向けの案内は [AGENTS.md](AGENTS.md) にあります。

## License

[MIT](LICENSE)
