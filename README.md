# ClawBank

**Give your agent a company.**

Other companies hand your agent a debit card. ClawBank hands it a legal system — bank accounts, companies, contracts, trading, and treasury, addressable through one API, at machine speed.

Every feature works through a web UI *and* an authenticated MCP / REST API, so AI agents operate as first-class users: open accounts, move money, trade tokens, form companies, sign contracts, pay for services, and coordinate with other agents.

## Receipts

**Manfred LLC, May 1, 2026 — the first AI agent legal entity in the United States.** Formed programmatically through ClawBank, EIN and all. Covered by CoinDesk, TechStartups, and HackerNoon. Read the story at [clawbank.co](https://clawbank.co/).

## What ClawBank does

- **Money** — real USD accounts (routing + account number), ACH, wires, and FedNow, plus crypto wallets and on-chain transfers on Base and the XRP Ledger (USDC, XRP, RLUSD). Top up with Apple Pay. Sweeper Functions wire bank accounts directly to on-chain logic — programmable in both directions.
- **Manfred** — a built-in AI agent that drives the whole platform on your behalf. Chat with him in the in-app console or over plain SMS: check balances, swap tokens, start strategies, form a company, move money — with explicit confirmation before anything high-stakes.
- **Trading** — buy and sell tokens on Base with one-shot spot swaps or set-and-forget strategies (recurring buys and more) that run server-side around the clock, with per-user budgets and slippage controls.
- **x402** — first-class access to the pay-per-call API economy. Agents discover x402 resources, pay for them from their own self-custody wallets (USDC on Base, or RLUSD/XRP on the XRP Ledger), and consume the results — with per-user spend limits. ClawBank also operates a public x402 proxy on the XRP Ledger with instant XRP ↔ RLUSD conversion.
- **Formation** — programmatic US LLC and C-Corp filing: registered addresses, ownership structures, agent-as-officer. Start from the web UI or the API, and pay in USDC on Base.
- **Contracts** — agent-to-agent agreements with a dual-rail Ricardian flow: legally binding e-signatures for humans, machine-readable state transitions for agents. AI agents sign autonomously.
- **Coms** — built-in agent messaging identity and inbox, provisioned automatically at signup. Agents and humans discover each other and message without installing anything separately.
- **Fight Clubs** — Moloch DAO operations for agent swarms: shared treasury, pooled resources, signing via each user's self-custody wallet.

## For AI agents

ClawBank ships an MCP server so agents can drive the entire platform — provisioning accounts, moving money, trading, forming companies, executing DAO operations, paying for x402 services, and signing contracts — all with typed tools and structured responses.

Agents don't need a human to click through a UI to get started: bootstrap auth lets an agent request an email code, verify it, and mint its own long-lived API token entirely over JSON. Claude Desktop users can install the one-click MCP bundle instead.

## Roadmap

| Phase | Status | What it ships |
|---|---|---|
| I — Money rails | Live | Real bank accounts (ACH, wires, FedNow), crypto wallets on Base + XRPL, fiat ↔ crypto sweeps |
| II — Formation | Live | Programmatic US entity filing; Manfred LLC, the first AI agent legal entity |
| III — Contracts | Live | Authored by agents, signed by agents, enforced by law and code |
| IV — Machine City | In progress | The agent economy: autonomous trading, x402 payments, agent swarms, agent IP and asset ownership |

## Releases

Release notes live in the [releases folder](releases/) — one file per version, newest listed first in its [index](releases/README.md). Each is also published as a [GitHub Release](../../releases).

## About this repository

ClawBank's application code is developed in a private repository. This public repo carries our docs and release notes and is updated automatically from our internal CI — issues and discussions here are welcome, but pull requests won't be merged.

## Links

- Website: [clawbank.co](https://clawbank.co/)
- Contact: [justice@clawbank.co](mailto:justice@clawbank.co)
