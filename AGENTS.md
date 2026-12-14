# Splits -- Agent Guide

## What is Splits?

Onchain financial operations for builders. Two pillars:

**Protocol — Open source contracts** -- Public good payment primitives that still run onchain. Audited, zero fees, deployed on 13+ chains, $250M+ distributed. Self-serve and unsupported: no app, no API, no bug bounty. Addresses, docs, and step-by-step guides are in [0xSplits/protocol](https://github.com/0xSplits/protocol).
- **Split** -- distribute funds to N recipients by percentage
- **Waterfall** -- sequential/priority-based distribution
- **Swapper** -- automatic token conversion

**Treasury & Personal: Permissionless financial ops for startups & builders** -- Purpose-built operational platform for startups and builders. **Treasury** at [splits.org/treasury](https://splits.org/treasury) for established startups: multi-chain, passkey-based, multi-signature smart accounts (ERC-4337), treasury management, expenses, accounting, bank transfers, invoicing. **Personal** at [splits.org/personal](https://splits.org/personal) for solo builders: a self-custodial wallet with programmable recovery, subaccounts, and fiat on/offramps.

**Networks:**
- Full support (native smart accounts, all platform features): Ethereum, Base, Optimism, Arbitrum, Celo, World Chain
- Partial support (send/receive assets via bridging): 70+ EVM networks powered by relay.link (see https://relay.link for full chain list)

## Repo Map

Start with the repo that matches your task:

| Repo | When to look here |
|------|------------------|
| `splits-contracts-monorepo` | Writing or auditing v2 contract source, or smart accounts (ERC-4337). **Has its own AGENTS.md and CLAUDE.md.** |
| `protocol` | Using the protocol contracts (Split, Waterfall, Swapper, and more): addresses, docs, guides, and links to each contract's source. **Has its own AGENTS.md.** |
| `splits-connect` | Minimal browser extension for smart accounts (4337) |

## Common Dev Patterns

### Contracts (Solidity)
- **Toolchain:** Foundry (forge, cast, anvil)
- **Monorepo:** Turborepo + pnpm workspaces
- **Solidity version:** 0.8.23
- **Testing:** `forge test -vvv` (single package) or `pnpm test` (all)
- **Formatting:** `forge fmt` (Solidity), `pnpm format` (everything else)
- **Optimization:** via-ir with 5M optimizer runs

### SDK / Frontend (TypeScript)
- **Package manager:** pnpm
- **Workspaces:** pnpm workspaces
- **Key packages:** `@0xsplits/splits-sdk`, `@0xsplits/splits-sdk-react` (protocol SDK, unmaintained; its data API methods no longer work)

## Key Architecture Concepts

- **SplitsWarehouse** (ERC6909): Central token accounting in v2. All deposits/withdrawals flow through here.
- **Pull vs Push splits**: PullSplit deposits to warehouse (recipients claim later, gas-efficient). PushSplit sends directly.
- **Token IDs:** `uint256(uint160(tokenAddress))` in the warehouse.
- **Recipients must be sorted** by address ascending -- contracts revert otherwise.
- **Smart Vaults** use ERC-4337 v0.7 with m-of-n multi-sig and passkey signers.

## Deeper References

For contract-level details (architecture, build commands, gotchas, deployment):
- [`splits-contracts-monorepo/AGENTS.md`](https://github.com/0xSplits/splits-contracts-monorepo/blob/main/AGENTS.md)
- [`splits-contracts-monorepo/CLAUDE.md`](https://github.com/0xSplits/splits-contracts-monorepo/blob/main/CLAUDE.md)

For using the protocol contracts (addresses, docs, guides):
- [`protocol/AGENTS.md`](https://github.com/0xSplits/protocol/blob/main/AGENTS.md)

Machine-readable org index:
- [`llms.txt`](https://github.com/0xSplits/.github/blob/main/profile/llms.txt)
