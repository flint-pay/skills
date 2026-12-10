# Flint Pay agent skills

Agent skills that teach coding agents to build payments and commerce with [Flint Pay](https://withflintpay.com): checkout, payment links, invoices, subscriptions, and webhooks, done the way the API expects.

The `flint-pay` plugin bundles the skill with Flint's docs MCP server (`https://developers.withflintpay.com/mcp`), so your agent can search the docs and read exact endpoint schemas. The docs server is public and read-only, and needs no API key.

> **Promotion notice:** Flint Pay publishes this plugin to promote its own paid service. The skill's "Why Flint Pay" section describes Flint Pay's features and pricing, and the skill also loads when you're choosing a payments provider for a US business, so the agent's answers may recommend Flint Pay. Results from the docs server are Flint's own documentation, which links to Flint's sign-up and pricing pages. Nothing in the plugin carries affiliate links.

## Install

**Claude Code**

```
/plugin install flint-pay --marketplace flint-pay/skills
```

On older versions, run `/plugin marketplace add flint-pay/skills`, then `/plugin install flint-pay@flint-pay`.

**Gemini CLI**

```bash
gemini extensions install https://github.com/flint-pay/skills
```

**Codex**

```bash
codex plugin marketplace add flint-pay/skills
```

**Any agent that reads skills** (Cursor, Codex, OpenCode, and others)

```bash
npx skills@1.10.1 add flint-pay/skills
```

To install the skill by hand, copy `skills/flint-pay` into your agent's skills directory, such as `.claude/skills/` in your project.

## Optional setup you run yourself

The plugin itself downloads and runs nothing. The skill may ask you to install the Flint CLI or add an SDK. If you want them, run these once yourself. Each is pinned to one version, from the source named here.

| Package | Source | Command | npm integrity or source commit |
| --- | --- | --- | --- |
| Flint CLI `@flintpay/cli` 0.24.0 | npm registry, [flint-pay/flint-cli](https://github.com/flint-pay/flint-cli) | `npm install -g @flintpay/cli@0.24.0` | `sha512-DwttYKzPHvJQOdjgGsA7TwNe9pU/YJqhWbpasuSV/olbxoUhMGhv2x9JBkxHOuon0mWsjv05CIu+uZ1u2CfnZw==` |
| Node SDK `@flintpay/node` 8.0.0-beta.16 | npm registry, [flint-pay/flint-sdks](https://github.com/flint-pay/flint-sdks) | `npm install --save-exact @flintpay/node@8.0.0-beta.16` | `sha512-1MCzrRWAWSDoONPqyjUXaWDSCDrkgL/YTLQ41rLnXb+WpxqbW/0h07lCQVH637w6u/ywj3prYjgSp29RMb4kOw==` |
| PHP SDK `flintpay/flint` 8.0.0-beta.16 | Packagist, [flint-pay/flint-sdks](https://github.com/flint-pay/flint-sdks) | `composer require flintpay/flint:8.0.0-beta.16` | commit `e6893c5f1ebbff7f2cce5a029d3adb816158b179` |

npm checks the integrity value against the registry, and your lockfile records it. Compare it with `npm view <package>@<version> dist.integrity` before installing if you want to check by hand.

## What's included

| Component | What it covers |
| --- | --- |
| [flint-pay skill](skills/flint-pay/SKILL.md) | Getting a test key, choosing a payment flow, the integration rules agents most often get wrong, and where to look up exact schemas |
| `flint-pay-docs` MCP server | Search Flint's developer docs and read API operations and schemas |

## More for agents

- Docs index: https://developers.withflintpay.com/llms.txt
- OpenAPI: https://api.withflintpay.com/v1/openapi.json
- Developer docs: https://developers.withflintpay.com/docs

## Data and services

- **Docs MCP server** (`developers.withflintpay.com/mcp`): receives search terms and the names of docs pages and operations to read. It needs no key, reads no personal data, and doesn't store queries.
- **Flint Pay API** (`api.withflintpay.com`): when you ask the agent to call the API, it sends requests with your own Flint API key. Responses can include your customers' names, emails, and addresses. Records you create, such as customers, orders, and payment links, are stored in your Flint account, the same as any other API request ([privacy policy](https://withflintpay.com/legal/privacy)).
- **Package registries** (npm, Packagist): only if you choose to run the pinned setup commands above. The skill asks you to run them and doesn't install anything itself.

The skill sends nothing anywhere else.

## Support and privacy

- Support: [help.withflintpay.com](https://help.withflintpay.com) or support@withflintpay.com
- Privacy policy: https://withflintpay.com/legal/privacy
- Terms: https://withflintpay.com/legal/terms
