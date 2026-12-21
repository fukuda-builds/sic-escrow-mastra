# sic-escrow-mastra

Mastra integration for [sic-escrow-mcp](https://github.com/siccfo/sic-escrow): escrow tools, an agent example, and a demo flow for USDC escrow on Base.

> Status: public proposal / scaffolding for siccfo/sic-escrow#111. The runnable example is being built against the public sic-escrow-mcp interface; this README documents the integration design so it can be reviewed before implementation is finalized.

## Why Mastra

Mastra is a TypeScript agent framework with first-class tools, agents, and workflows. Wrapping sic-escrow-mcp as Mastra tools lets a Mastra agent create, fund, check, and release escrows through typed tool calls instead of ad-hoc prompts, with human confirmation before any value-moving step.

## Planned tools

| Mastra tool | Purpose |
| --- | --- |
| `createEscrow` | Create an escrow for a counterparty, amount (USDC), and terms/deadline |
| `fundEscrow` | Fund a created escrow on Base |
| `getEscrow` | Read escrow state (amount, parties, status, deadline) |
| `releaseEscrow` | Release funds to the seller after delivery is confirmed |
| `refundEscrow` | Refund the buyer when terms are not met / deadline passes |
| `listEscrows` | List escrows for an address |

Each tool will validate inputs with a schema (address format, positive amount, deadline in the future) and return structured results (escrow id, status, transaction hash) that the agent can cite back to the user.

## Agent example (design)

```ts
import { Agent } from "@mastra/core/agent";
import { escrowTools } from "./tools/escrow";

export const escrowAgent = new Agent({
  name: "escrow-agent",
  instructions:
    "Help users transact safely with USDC escrow on Base. " +
    "Always confirm counterparty, amount, and terms before creating or funding an escrow, " +
    "and never release funds without explicit user confirmation of delivery.",
  tools: escrowTools,
});
```

## Demo flow

1. Buyer asks the agent to escrow 25 USDC for a deliverable from a seller address.
2. Agent confirms counterparty, amount, terms, and deadline, then calls `createEscrow`.
3. Buyer funds the escrow (`fundEscrow`); agent reports the transaction hash.
4. Seller delivers; buyer confirms; agent calls `releaseEscrow`.
5. If the deadline passes without delivery, agent helps the buyer call `refundEscrow`.

## Safety

- No private keys or secrets in this repo; keys come from environment variables only.
- Value-moving tools (fund / release) require explicit user confirmation in the agent instructions.
- Amounts, addresses, and deadlines are schema-validated before any on-chain call.
- Start on a testnet / small amounts before mainnet use.

## Roadmap

- [ ] Mastra tool wrappers for sic-escrow-mcp (create / fund / get / release / refund / list)
- [ ] Runnable agent example with environment-based configuration
- [ ] End-to-end demo script and transcript
- [ ] Tests for input validation and tool result shaping

## License

MIT
