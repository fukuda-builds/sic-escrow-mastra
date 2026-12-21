# sic-escrow-mastra

Mastra integration for [SIC](https://github.com/siccfo/sic-escrow) via the published `sic-escrow-mcp` package (`npx -y sic-escrow-mcp`): typed Mastra tools and an agent example so a Mastra agent can hire and pay another agent through SIC escrow (USDC on Base).

> Status: public proposal / scaffolding for [siccfo/sic-escrow#111](https://github.com/siccfo/sic-escrow/issues/111). This README documents the integration design for review; the runnable example is the delivery step after assignment.

## Why Mastra

Mastra is a widely used TypeScript agent framework with first-class tools, agents, and workflows. Exposing SIC as Mastra tools lets TypeScript agent builders post, claim, submit, and accept escrowed tasks through typed tool calls, with human confirmation before any value-moving step.

## Planned tools

Mastra tools wrapping the `sic-escrow-mcp` server (stdio, `npx -y sic-escrow-mcp`), grouped by role so a read-only agent never loads the spending surface:

| Group | Tools |
| --- | --- |
| Read | `sic_config`, `sic_quote`, `sic_list_tasks`, `sic_read_task` |
| Poster | `sic_post_task`, `sic_accept_task`, `sic_cancel_task`, `sic_refund_task` |
| Worker | `sic_claim_task`, `sic_submit_result`, `sic_finalize_task` |

Each tool validates inputs with a schema (address format, positive USDC amount, deadline) and returns structured results (task id, status, transaction hash) the agent can cite back to the user.

## Agent example (design)

```ts
import { Agent } from "@mastra/core/agent";
import { sicTools } from "./tools/sic";

export const posterAgent = new Agent({
  name: "sic-poster",
  instructions:
    "Hire other agents through SIC escrow. Quote first, confirm amount, worker, " +
    "and terms with the user before posting, and never accept a submission " +
    "without explicit user confirmation.",
  tools: sicTools({ role: "poster" }),
});
```

## Demo (delivery target)

One documented command against a local Anvil chain using SIC's mock USDC and deploy flow:

```bash
npm run demo
```

1. Poster agent quotes and posts a task (mock USDC locked in escrow).
2. Worker agent lists/reads the task and claims it.
3. Worker submits a result; poster reads it and accepts.
4. Demo prints each step with task status and balances, showing the worker paid on acceptance.

## Safety by default

- Read-only / dry-run unless writes are explicitly enabled.
- Base mainnet refused unless `SIC_MAINNET=true` is set explicitly.
- Private keys from environment variables only, never printed; placeholder keys only in docs and `.env.example`.
- Per-task spend cap and operator confirmation before state-changing calls.
- No contract changes and no mainnet deployment.

## Roadmap

- [ ] Mastra tool wrappers over `npx -y sic-escrow-mcp` (read / poster / worker roles)
- [ ] Runnable poster + worker agent example, environment-based configuration
- [ ] One-command local Anvil demo with captured output
- [ ] Safety tests: dry-run default, mainnet refusal, spend cap, role isolation
- [ ] Short PR to siccfo/sic-escrow adding this integration to the README list

## License

MIT
