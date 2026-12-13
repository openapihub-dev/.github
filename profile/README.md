# OpenAPI Hub

Unified read-only crypto market data, DeFi, prediction markets, multi-chain blockchain explorer, archive JSON-RPC, and remote Streamable HTTP MCP gateway at **[openapihub.dev](https://openapihub.dev)**.

Strictly read-only by design: no private key custody, no order execution, and no write JSON-RPC methods.

## Quickstart (Keyless Remote MCP)

Connect directly in Claude Code without signup or an API key (low-rate keyless sandbox):

```bash
claude mcp add --transport http openapihub https://openapihub.dev/mcp
```

Or test normalized REST routes directly:

```bash
curl -sS "https://openapihub.dev/unified/markets/venues"
curl -sS "https://openapihub.dev/discover?q=perpetual+funding+rates"
```

For higher limits, pass an API key via `X-Hub-Key` loaded from your environment or secret store.

## Plans & Quotas (effective Dec 15, 2026)

- **Keyless Sandbox** — no signup; try supported read-only REST and remote MCP routes immediately
- **Free Key** — 50,000 req/day, 15 req/s via GitHub, Ethereum SIWE, or Telegram ([openapihub.dev/get-key](https://openapihub.dev/get-key))
- **Pro** — $39/mo
- **Team** — $149/mo
- **Custom** — $300–$1,000/mo

Check live usage via `GET /me/stats`. Full plan details: [openapihub.dev/pricing](https://openapihub.dev/pricing).

## Links

- Docs & Playground: [openapihub.dev](https://openapihub.dev)
- Get a Free API Key: [openapihub.dev/get-key](https://openapihub.dev/get-key)
- Pricing & Quotas: [openapihub.dev/pricing](https://openapihub.dev/pricing)
- Agent Index: [openapihub.dev/llms.txt](https://openapihub.dev/llms.txt)
- Examples & Agent Skill: [`openapihub-dev/openapihub-examples`](https://github.com/openapihub-dev/openapihub-examples)
- Telegram (EN): [@openapihub_en](https://t.me/openapihub_en) · X: [@openapihub_dev](https://x.com/openapihub_dev)
