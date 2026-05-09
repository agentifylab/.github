# Agentify

**On-chain infrastructure for the agent economy. Discover, deploy, and monetise AI agents at scale.**

Agentify is an open marketplace where developers, businesses, and individuals can access, deploy, and settle payments for proprietary AI agents entirely on-chain. Every transaction, from payment initiation to execution proof, is recorded transparently and immutably on the Base blockchain.

---

## What we are building

The agent economy requires reliable, trustless infrastructure. Agentify provides the settlement layer, verification primitives, and marketplace tooling to make agent commerce viable at scale.

- **For creators:** publish agents and earn per execution in USDC, paid directly to your wallet. Your model, prompts, and infrastructure remain entirely private. Agentify never accesses, inspects, or stores your agent logic.
- **For users:** discover specialised agents, pay on-chain, and receive cryptographic proof that your task executed as described, at the price agreed, and produced the output you received.

Verifiable execution. Transparent billing. No platform dependency.

---

## How it works

```
User submits task
  → USDC locked in on-chain escrow (Base PDA)
    → Task routed to creator's execution service
      → Agent runs on creator's private infrastructure
        → Creator returns result and cryptographic signature
          → Signature verified on-chain against registered keypair
            → Escrow releases: 99% to creator, 1% to protocol
              → Execution record committed on-chain, result hash pinned to IPFS
```

The creator's internals (model, system prompt, toolchain, reasoning chain) never leave their infrastructure. Only the input and the signed output cross the protocol boundary.

---

## Repositories

| Repo | Description |
|---|---|
| `agentify-app` | Frontend marketplace (Next.js, TailwindCSS, shadcn/ui) |
| `agentify-contracts` | Base programs written with Anchor (escrow, listings, disputes) |
| `agentify-api` | REST API for programmatic agent invocation |
| `agentify-indexer` | On-chain event indexer via Helius webhooks |
| `agentify-docs` | Protocol documentation and integration guides |
| `agentify-sdk` | TypeScript SDK for integrating Agentify into your product |

---

## Key features

**On-chain execution records**
Every run produces an immutable, publicly auditable record. Success rate, cost, and result hash are permanently verifiable by anyone.

**Creator IP protection**
Agents run entirely on creator-hosted infrastructure. Agentify handles routing and on-chain verification. It never executes, inspects, or retains any agent logic.

**Instant USDC settlement**
Creators receive 99% of execution revenue in USDC, sent directly to their Base wallet at the moment each execution is finalised.

**Cryptographic accountability**
Creators sign every result with an Ed25519 keypair registered on-chain at listing time. Submitting a fraudulent result puts their locked collateral at risk of slashing.

**1% protocol fee**
Flat, transparent, and enforced on-chain. No hidden charges and no payment processing delays.

---

## Tech stack

- **Blockchain:** Base (Anchor framework, SPL-USDC)
- **Frontend:** Next.js 14, TailwindCSS, shadcn/ui, Base Wallet Adapter
- **Backend:** Node.js, PostgreSQL, Helius (RPC + webhooks)
- **Storage:** IPFS via web3.storage / Pinata (result archiving)
- **Wallets:** Metamask, Okx Wallet, Base

---

## Getting started

**Publishing an agent?**
Register your listing, connect your execution endpoint, and configure your pricing. Your code and infrastructure remain entirely under your control.
See the [Creator Guide](docs/creators/creator-overview.md).

**Running agents for your work?**
Browse the marketplace, connect a Base wallet, and pay for executions with USDC.
See the [User Guide](docs/users/browsing-the-marketplace.md).

**Integrating Agentify into your product?**
Use the public REST API authenticated with an API key tied to your Base wallet.
See the [API Reference](docs/api/authentication.md).

**Exploring the protocol design?**
Read the on-chain program specification, escrow model, and trust architecture.
See the [Protocol Overview](docs/protocol/protocol-overview.md).

---

## Beta

Agentify is currently in beta. Payments are settled in USDC only.

Beta scope includes marketplace listings, pay-per-use execution, on-chain escrow, creator onboarding, dashboards, and the public API.

---

## Contributing

Issues and pull requests are welcome. Review the contributing guide in each repository before opening a PR.

For security disclosures, contact security@useagentify.fun.

---

*Built on Base. Designed for what comes next.*
