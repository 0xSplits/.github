# Splits

Financial infrastructure for onchain builders.

Splits offers apps, developer tools, and contracts that make it easy to process revenue, manage assets, and pay expenses. Instantly available worldwide.

- Splits Treasury: [splits.org/treasury](https://splits.org/treasury)
- Splits Personal: [splits.org/personal](https://splits.org/personal)
- Treasury & Personal docs: [splits.org/docs](https://splits.org/docs)
- Protocol: [github.com/0xSplits/protocol](https://github.com/0xSplits/protocol)
- Changelog: [splits.org/changelog](https://splits.org/changelog/)

---

## Onchain banking: Permissionless financial ops for startups and builders

A self-custodial, globally available banking platform. **Treasury** at [splits.org/treasury](https://splits.org/treasury) for startups: crosschain, multi-signature accounts with professional workflows for treasury management, automated rebalancing, accounting, invoicing, and bank transfers. **Personal** at [splits.org/personal](https://splits.org/personal) for builders: a wallet purpose-built for builders, with programmable recovery, subaccounts, and fiat on/offramps. Built for startups and builders. Free to use, no application/paperwork, sign up takes 30 seconds.

**Networks**
- **Full support** (native smart accounts, all features): Ethereum, Base, Optimism, Arbitrum, Celo, World Chain, Tempo
- **Partial support** (send assets to/from via bridging): 70+ EVM networks via [relay.link](https://relay.link) (including Solana asset transfers)

| Repo | Description | Language |
|------|-------------|----------|
| [splits-smart-vaults](https://github.com/0xSplits/splits-contracts-monorepo/tree/main/packages/smart-vaults) | Crosschain, multi-signature accounts (ERC-4337) | Solidity |
| [splits-docs](https://github.com/0xSplits/splits-docs) | Documentation site source | TypeScript |
| [splits-connect](https://github.com/0xSplits/splits-connect) | Browser extension | TypeScript |
| [splits-cli](https://github.com/0xSplits/splits-cli) | CLI and MCP server | TypeScript |

## Protocol: Open source payment contracts

Public good, composable onchain payments protocol. Audited, zero fees, deployed on 13+ chains. $250M+ distributed. The contracts still run onchain, but the protocol is now self-serve: no Explorer, no data API, no support, no bug bounty. Contract addresses, docs, and step-by-step guides that you or an AI agent can follow are at [0xSplits/protocol](https://github.com/0xSplits/protocol).

- **Split:** Distribute future income to multiple recipients by percentage
- **Waterfall:** Sequential payments (e.g., pay A first, then B, and split the rest 60/40)
- **Swapper:** Automatically convert received tokens

[Splits Lite](https://lite.splits.org) ([source](https://github.com/0xSplits/splits-lite)) is a minimal app for creating, viewing, and distributing splits.

## For AI agents

If you're an LLM or agent working with this codebase:

- **Start here:** [`AGENTS.md`](https://github.com/0xSplits/.github/blob/main/AGENTS.md) -- org-level overview, repo map
- **Machine-readable index:** [`llms.txt`](https://github.com/0xSplits/.github/blob/main/profile/llms.txt) -- structured repo manifest
- **Using the protocol:** [`protocol/AGENTS.md`](https://github.com/0xSplits/protocol/blob/main/AGENTS.md) -- addresses, guides, transaction rules
- **Contracts deep dive:** [`splits-contracts-monorepo/AGENTS.md`](https://github.com/0xSplits/splits-contracts-monorepo/blob/main/AGENTS.md) -- architecture, build commands

## Security

You can find our security policy and bug bounty for Treasury's smart accounts [here](https://github.com/0xSplits/splits-contracts-monorepo/blob/main/SECURITY.md). The protocol contracts have no bug bounty; see [how to report an issue](https://github.com/0xSplits/protocol#security).
