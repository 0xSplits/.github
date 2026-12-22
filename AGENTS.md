# Splits agent guide

Every public content page on splits.org is available as Markdown. Replace the trailing slash with `.md`. For example, `/docs/accounts/` becomes [`/docs/accounts.md`](https://splits.org/docs/accounts.md). For the homepage, use [`/index.md`](https://splits.org/index.md). The [sitemap](https://splits.org/sitemap.md) lists all pages, including blog posts and changelog entries.

## Choose the right project

| Task | Start here |
| --- | --- |
| Read balances, manage a workspace, or propose a payment | [Agents & API](https://splits.org/docs/introduction/agents/) and the [Splits CLI and MCP server](https://github.com/0xSplits/splits-cli) |
| Give an agent its own budget or require a human co-signer | [AI agent account setup](https://splits.org/solutions/ai-agents/) |
| Connect a Splits account to a third-party app | [Splits Connect](https://github.com/0xSplits/splits-connect) |
| Read or distribute a split, withdraw earnings, or look up a deployed contract | [Protocol agent guide](https://github.com/0xSplits/protocol/blob/main/AGENTS.md) and [deployments](https://github.com/0xSplits/protocol/tree/main/deployments) |
| Work on smart account or Splits v2 contract code | [Contracts monorepo](https://github.com/0xSplits/splits-contracts-monorepo) and its [development instructions](https://github.com/0xSplits/splits-contracts-monorepo/blob/main/AGENTS.md) |
| Explore PACT, the experimental fundraising tool on Base | [PACT docs](https://splits.org/docs/experiments/pact/) and [source](https://github.com/0xSplits/pact) |

## Working with a Splits workspace

Treasury, Personal, and Agents use self-custodied accounts. Each account has its own signers and approval threshold. Check [network support](https://splits.org/docs/introduction/networks-and-assets/) for the requested operation. A network can be a transfer destination without supporting all account features.

- Use the [setup guide](https://splits.org/docs/introduction/agents/) for the current CLI and MCP commands. To join an existing workspace, use browser approval and request only the scopes the task needs. Keep credentials local.
- Check the active workspace, member, and scopes with `splits auth whoami`. API scopes control API access. Signing a transaction also requires a key in the sending account's signer set.
- Distinguish proposing from signing. Before signing, confirm the network, sending account, recipient, amount, and contract calls match what the user authorized. The last required signature can trigger execution.
- Never ask for a private key, seed phrase, or API key in chat. See [workspace recovery](https://splits.org/docs/workspaces/recovery/) for recovery options.

## Working with the protocol

Use [protocol guides](https://github.com/0xSplits/protocol/tree/main/guides) for direct contract interactions. Confirm the chain and contract version before using an address. Verify current state onchain through an RPC endpoint. A historical snapshot can help find contracts but cannot establish current balances.

Follow the [Treasury security policy](https://github.com/0xSplits/splits-contracts-monorepo/blob/main/SECURITY.md) or the [protocol reporting instructions](https://github.com/0xSplits/protocol#security) for private disclosure.
