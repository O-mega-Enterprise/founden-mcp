# founden-mcp

MCP server for [Founden](https://founden.ai?utm_source=npm&utm_medium=mcp-readme). Sketch a company with live `.com`/`.co`/`.ai`/`.app` domain checks using **zero API key**, or build and iterate on a real autonomous software company through Claude Desktop, Cursor, Windsurf, VS Code, or ChatGPT.

## Quickstart: Keyless Remote MCP (no install, no API key)

Connect directly to Founden's hosted Streamable HTTP MCP endpoint:

```text
https://founden.ai/v1/founden/mcp
```

Docs & client setup: https://founden.ai/mcp

## Install (local stdio via `npx`)

Claude Desktop / Cursor (`mcp.json`). Leave `FOUNDEN_API_KEY` empty to use `sketch_company` keyless, or add your `omk_` key from https://founden.ai/app/build to run API builds:

```json
{
  "mcpServers": {
    "founden": {
      "command": "npx",
      "args": ["-y", "founden-mcp"],
      "env": { "FOUNDEN_API_KEY": "" }
    }
  }
}
```

## Tools

| Tool | Auth | Description |
|------|------|-------------|
| `sketch_company(idea, name, offer, audience)` | **Keyless** | Sketch a company, check live `.com`/`.co`/`.ai`/`.app` registrar availability, and return a pre-filled launch URL into Founden. |
| `build_company(prompt, company_id?)` | `omk_` key | Start (or continue, on your default company) a build from a plain-language description. Returns an `execution_id`. Metered. |
| `get_build(execution_id)` | `omk_` key | Get build status and the live preview URL. |
| `message_build(execution_id, prompt)` | `omk_` key | Send a follow-up instruction to a running build. Metered. |

## Related developer tools

- **Prototype-to-company CLI (`npx founden`, zero API key):**
  ```bash
  npx founden check .
  npx founden "Online booking and Stripe deposit portal for my consulting practice"
  ```
- **Founden Desktop for Mac** (Apple Silicon, runs Claude Code, Codex, or Antigravity locally on your own AI plan):
  ```bash
  brew tap founden-bot/tap && brew install --cask founden
  ```
- **Finish a Lovable, Bolt.new, Replit, v0, Rocket.new, or Anything Prototype:** https://founden.ai/finish-your-app
- **Blueprint & Cost Estimator (zero login):** https://founden.ai/blueprint

## Pricing

- **Free account & preview:** Preview your drafted homepage and check live domain availability free (no card required).
- **Pay only when you earn ($0/mo):** **$0/month + 10% of what your companies receive**, exclusively inside Founden Desktop for Mac using your own Claude, Codex / ChatGPT, or Google AI plan with **unlimited desktop credits** and autonomous revenue operations. Card required ($0 due today), Founden badge removes automatically on first revenue, 3-month no-revenue cutoff (compare 12-month costs in the [Break-Even Calculator](https://founden-bot.github.io/ai-app-builder-benchmarks-2027/revenue-share-calculator/) or open the live [Autonomous SaaS Starter in StackBlitz](https://stackblitz.com/github/founden-bot/autonomous-saas-starter-2027)).
- **Pro:** **$9 first month** (1,000 cloud credits), then **$29/mo** (2,000 cloud / 20,000 desktop credits per month) or **$278/yr (Save 20%)**. Cancel anytime.
- **One-Time Pack:** **$19 once** for 1,000 cloud credits (valid for 12 months, no monthly subscription).
- **Max:** **$99/mo** ($950/yr, Save 20%): 8,000 cloud / 80,000 desktop credits per month.
- **Team:** **$249/mo** ($2,390/yr, Save 20%): 24,000 cloud / 240,000 desktop credits per month, up to 4 teammates, and pay by invoice.

Full live pricing: https://founden.ai/plans

## Remote HTTP transport

```bash
FOUNDEN_API_KEY=omk_... npx founden-mcp --http --port 3100
```

## License

MIT
