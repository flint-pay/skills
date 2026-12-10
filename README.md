# Flint Pay agent skills

Agent skills that teach coding agents to build payments and commerce with [Flint Pay](https://withflintpay.com): checkout, payment links, invoices, subscriptions, and webhooks, done the way the API expects.

## Install

```bash
npx skills add flint-pay/skills
```

The skill works with Claude Code, Codex, Cursor, and other agents that read `SKILL.md` files. To install it by hand, copy `skills/flint-pay` into your agent's skills directory, such as `.claude/skills/` in your project.

## Skills

| Skill | What it covers |
| --- | --- |
| [flint-pay](skills/flint-pay/SKILL.md) | Getting a test key, choosing a payment flow, the integration rules agents most often get wrong, and where to look up exact schemas |

## More for agents

- Docs MCP server: `https://developers.withflintpay.com/mcp` (public, read-only, no key)
- Merchant MCP server: `https://api.withflintpay.com/mcp`
- Docs index: https://developers.withflintpay.com/llms.txt
- OpenAPI: https://api.withflintpay.com/v1/openapi.json
- Developer docs: https://developers.withflintpay.com/docs
