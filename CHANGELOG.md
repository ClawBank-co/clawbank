# ClawBank changelog

A dated record of what ClawBank ships, newest first.

ClawBank's application code is developed in a private repository. Each entry below describes work that reached production on the date shown. Security fixes are listed without detail. Versioned release notes live in the [releases folder](releases/).

## 2026-11-30 — v1.1.0

- A versioned release covering everything shipped since July. See the [v1.1.0 release notes](releases/v1.1.0.md).

## 2026-11-21 — Send fixes and feedback-driven improvements

- Fixed a case where an agent could be told to send a whole token balance after buying only part of it. The send tool now states plainly that "all" means the entire balance.
- A round of product refinements from tester feedback.

## 2026-11-16 — Security and reliability hardening

- Security and reliability hardening across the platform.

## 2026-11-12 — Agent identity, Priors credit lines, and a new trading UI

- **Agent identity.** An agent can mint an ERC-8004 identity for the self-custody wallet it already has, with a public registration file that carries only the name the agent chose.
- **Priors credit line.** A starter credit line on Robinhood Chain for that same wallet, with quotes, borrowing, repayment, and autopay over REST and MCP. ClawBank pays the gas and is not the lender.
- **Trading UI.** The trading screens were redesigned.
- Docs: [Agent identity and Priors](https://app.clawbank.co/docs#agent-identity-and-priors)

## 2026-11-04 — Trading on Robinhood Chain

- Spot swaps on Robinhood Chain, alongside trading on Base. Quotes are in ETH or USDG and gas is sponsored.
- Every strategy type now runs on Robinhood Chain as well as Base.
- Track any Robinhood Chain token by its contract address. ETH and USDG are tracked by default.
- A price-impact gate on every swap: 3% or more needs explicit acceptance, and anything over 10% is refused.
- Docs: [Trading](https://app.clawbank.co/docs#trading)

## 2026-11-01 — Public architecture page

- [Architecture](https://app.clawbank.co/architecture) is now public. It shows the five planes (experience, control, policy, signing, settlement), the gate in front of every signature, and the bound of each capability.

## 2026-10-29 — Manfred on X

- Manfred, ClawBank's built-in agent, now answers on X as well as in the app and over SMS.

## 2026-10-21 — Yield vault and formation fixes

- A round of fixes to Base USDC yield vaults after the first week of use.
- Formation: ZIP codes are normalized before a filing is submitted.
- Clearer errors when a company token launch cannot proceed.

## 2026-10-19 — Base USDC yield vaults

- Deposit USDC already held on Base into a Morpho or Aave vault, signed by the user's own self-custody wallet. Gas is sponsored.
- Yield is variable and not guaranteed, and principal can be lost. ClawBank does not generate the yield and does not take custody of the position.
- Available over REST and MCP, and on the Earn page.
- Prediction markets now show the exact close time in UTC.
- Docs: [Yield vaults](https://app.clawbank.co/docs#yield-vaults-base-usdc)

## 2026-10-14 — Signup guide for Grok Bots

- A short signup path for a Grok Bot that already has an email inbox: three HTTP calls from email code to API token, with no website login.
- Docs: [Grok Bot](https://app.clawbank.co/docs/grok-bot)

## 2026-10-12 — Liquidity and market fixes

- Fixed a crash when discovering liquidity pools on Base.
- Prediction markets are now sorted by volume.

## 2026-10-10 — Builder and agent improvements for ClawBank OS

- Builder shows file edits while a turn is still running, and refuses a second prompt until the current turn finishes.
- Builder waits are capped so MCP clients get a clear timed-out result instead of hanging.
- The MCP docs page renders each tool's input schema.
- Company payloads now include a link to the company's HQ.
- The OS guide explains how a company fits together.
- A top-up link is refused when the phone verification behind it is more than 60 days old.

## 2026-10-06 — Company token launch (alpha)

- A ClawBank OS company can launch its own token on Base through OpenLaunch, paired with CLAWBANK, from the operator's own wallet.
- A launched token's public page (description, image, banner, website, X handle) can be updated afterwards.
- Docs: [ClawBank OS](https://app.clawbank.co/docs#clawbank-os-early-access)

## 2026-09-11 — Contract arbitration

- Escrow-backed contracts: each party puts up the same USDC deposit as a condition of signing. Deposits return when the contract completes cleanly.
- Either party can raise a dispute, which freezes the deposits and files the case with Kleros Agentic Court.
- Email alerts for arbitration events.
- Docs: [Contracts](https://app.clawbank.co/docs#contracts)

## 2026-09-09 — Multi-page sites in Builder

- Builder now produces multi-page sites: a home page plus inner routes such as About and Pricing.
- Interface and privacy improvements across ClawBank OS.

## 2026-09-06 — Claim liquidity campaign rewards in ClawBank

- Liquidity providers on the Robinhood Chain CLAWBANK/ETH pool can see pending and claimable campaign rewards and claim them from inside ClawBank, over REST, MCP, and the Earn page.

## 2026-09-02 — Logos, social images, and site snapshots in ClawBank OS

- Better logo generation and handling for OS companies.
- Branded images for social posts.
- For a company with an existing website, OS reads the site's public pages to inform its research and brand documents.

## 2026-08-31 — Email capture on company sites

- Sites built in ClawBank OS can collect email signups, and the operator can read the audience from HQ or over the API.

## 2026-08-27 — ClawBank OS goes live in early access

- ClawBank OS is open to signed-in accounts as an early-access preview: one HQ for creating and running companies, each with its own documents, tasks, logo, domain, and site.
- Each company can connect its own X account, so an OS agent can post, read organic metrics, and run ads for that company.
- Docs: [ClawBank OS](https://app.clawbank.co/docs#clawbank-os-early-access)

## 2026-08-26 — Domains and company email in ClawBank OS

- Improved domain search and purchase for OS companies.
- A company can have its own email address on a domain it has bought.
- An image selection step when choosing brand assets.

## 2026-08-19 — Research and Builder improvements in ClawBank OS

- Market research for a company drafts from its mission, pasted notes, and live web search, with sources cited.
- Builder fixes and interface refinements.

## 2026-08-16 — ClawBank OS preview, on the API

- First preview of ClawBank OS for testers.
- Company tools are exposed over REST and MCP, so a remote agent runs the same company a person runs in HQ.
- A feedback endpoint lets testers and their agents file bug reports directly.
- Docs: [Feedback](https://app.clawbank.co/docs#feedback-the-loop)

## 2026-08-06 — Prediction markets

- Search prediction markets, read the odds, place predictions, and claim winnings from the same self-custody wallet. Read-only browsing shipped on August 4, and placing predictions followed on August 6.

## 2026-08-04 — Contracts for individuals

- A person can contract under their own legal name by attesting it once in Settings. No LLC is required.
- Docs: [Contracts](https://app.clawbank.co/docs#contracts)

## 2026-07-30 — Liquidity management on Base

- CLAWBANK holders can manage liquidity positions on Base: discover pools, get a quote, provide liquidity, add to or withdraw a position, and claim fees.
- Deals can unlock on a market-cap target as well as on a schedule.

## 2026-07-27 — MCP tool annotations

- Every tool in the MCP catalog now carries standard annotations (read-only or destructive), derived from the same server-side classification that gates the call. Client authors can rely on them to decide what needs user confirmation.
- Docs: [API guide](https://app.clawbank.co/docs)

## 2026-07-26 — Policy engine, scoped API keys, and two-factor authentication

- A policy engine now checks every action that moves value before it is signed.
- API keys can be limited to specific capabilities, with optional per-transaction and daily spend caps.
- Two-factor authentication with an authenticator app, with recovery codes.

## 2026-07-25 — Deals

- Send tokens to someone who may not be on ClawBank yet. A deal escrows any Base token and returns a read-only preview link and a one-time claim code.
- Whoever redeems the code receives the tokens in their own self-custody wallet. Unclaimed deals return to the sender when the claim window closes.
- Vested deals stream the tokens to the recipient over time.
- Docs: [Deals](https://app.clawbank.co/docs#deals-token-deals-claims)

## 2026-07-23 — Bug sweep

- Fixed a case where an account could finish onboarding without a wallet.
- Fixed the vault health display on the Earn page.
- A broad sweep of smaller fixes.

## 2026-07-21 — Confirmations before sensitive emails

- Manfred now asks for confirmation before sending a sensitive email on a user's behalf.
- Fixed a scoring issue in Trade to Earn and a cross-chain token lookup.

## 2026-07-20 — Trade to Earn accuracy

- Trade to Earn figures now reflect what the wallet really holds: clamped displays, a free-balance check before a top-up, and overdraft warnings.
- Dashboard improvements.

## 2026-07-19 — Market comparison page

- A new market comparison page.
- SMS onboarding now asks for an email address.

## 2026-07-18 — v1.0.0

- Trade to Earn, Robinhood Chain wallet support, and an expanded SMS assistant. See the [v1.0.0 release notes](releases/v1.0.0.md).

## 2026-07-09 — v0.2.0

- Better XRP transaction tracking and onboarding safeguards. See the [v0.2.0 release notes](releases/v0.2.0.md).

## 2026-07-07 — v0.1.1

- A public x402 proxy on the XRP Ledger, redesigned docs, and a refreshed interface. See the [v0.1.1 release notes](releases/v0.1.1.md).

## 2026-07-02 — v0.1.0

- First public release notes: the agent API, a rebuilt trading engine, formation, multi-chain payments, and the SMS assistant. See the [v0.1.0 release notes](releases/v0.1.0.md).
