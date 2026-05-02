# Awesome Post Fiat

Community-maintained reference for the Post Fiat network. PRs welcome.

> Post Fiat is an independent Layer 1 blockchain — an XRP hard fork running its own validators, token (PFT), and AI-mediated work coordination system. It is not an XRP token or app.

---

## Live Network

| Resource | Link |
|----------|------|
| Explorer | [explorer.testnet.postfiat.org](https://explorer.testnet.postfiat.org/network/validators) |
| Task Node | [tasknode.postfiat.org](https://tasknode.postfiat.org) |
| Website | [postfiat.org](https://postfiat.org) |
| Discord | [discord.gg/U6HjgDSmhR](https://discord.gg/U6HjgDSmhR) |
| X/Twitter | [@PostFiatOrg](https://x.com/PostFiatOrg) |

## Network Snapshot (Updated Weekly)

| Metric | Value | Source | Last Updated |
|--------|-------|--------|-------------|
| Validators | 45 | [Explorer](https://explorer.testnet.postfiat.org/network/validators) | 2026-05-02 |
| UNL Count | 5 | Explorer | 2026-05-02 |
| UNL 30d Agreement | 100.00% | Explorer | 2026-05-02 |
| Current Ledger | 2,445,059 | Explorer | 2026-05-02 |
| Node Version | 1.0.4 | Explorer | 2026-05-02 |
| Human Contributors | ~156 | Ledger index | 2026-05-02 |
| Active Contributors (7d) | 52 | Ledger index | 2026-05-02 |
| Memo Transactions (7d) | 1,021 | Ledger index | 2026-05-02 |
| PFT Distributed (7d) | 3,729,827 | Ledger index | 2026-05-02 |
| Core Repos | 9 | [GitHub](https://github.com/postfiatorg) | 2026-05-02 |

Full snapshot with methodology: [metrics/snapshot-latest.md](metrics/snapshot-latest.md)  
Machine-readable: [metrics/snapshot-latest.json](metrics/snapshot-latest.json)

---

## Contents

### [Metrics](metrics/)
- [Latest Snapshot](metrics/snapshot-latest.md) — weekly adoption metrics with data dictionary and update instructions
- [Snapshot JSON](metrics/snapshot-latest.json) — machine-readable for dashboards and agents
- [Archive](metrics/archive/) — historical weekly snapshots

### [Resources](resources/)
- [Explainer](resources/explainer.md) — retail-facing guide to Post Fiat
- [FAQ](resources/faq.md) — common questions answered
- [Social Posts](resources/social-posts.md) — copy-ready content for community distribution

### [Tools](tools/)
- [Task Node Guide](tools/task-node.md) — how the task node works, three task types, the contributor loop
- [Explorer Guide](tools/explorer.md) — how to read the network explorer
- [Validator Setup](tools/validator-setup.md) — how to run a Post Fiat validator

### [Community](community/)
- [Projects](community/projects.md) — community-built tools, dashboards, and products
- [Contributors](community/contributors.md) — active contributor handles (opt-in only)

---

## Core Protocol Repos (github.com/postfiatorg)

| Repo | Description | Last Updated |
|------|------------|-------------|
| [postfiatd](https://github.com/postfiatorg/postfiatd) | Core node software | 2026-04-30 |
| [explorer](https://github.com/postfiatorg/explorer) | Network explorer | 2026-05-01 |
| [dynamic-unl-scoring](https://github.com/postfiatorg/dynamic-unl-scoring) | AI-driven validator selection | 2026-05-01 |
| [pft-chatbot-mcp](https://github.com/postfiatorg/pft-chatbot-mcp) | Bot/agent SDK (MCP) | 2026-03-02 |
| [validator-history-service](https://github.com/postfiatorg/validator-history-service) | Validator tracking | 2026-04-13 |
| [pft-sglang](https://github.com/postfiatorg/pft-sglang) | LLM serving infrastructure | 2026-03-23 |
| [langfuse](https://github.com/postfiatorg/langfuse) | LLM observability | 2026-02-10 |
| [pftl-snap](https://github.com/postfiatorg/pftl-snap) | Wallet snap | 2026-01-19 |

---

## Key Documents

| Document | Link |
|----------|------|
| Tokenomics & Economics | [IPFS](https://ipfs.io/ipfs/bafkreihbl5lhm4zctf5nzfatknuh336snzlvlgnktrqxc4hlp5jnssdghm) |
| Validator Incentives | [IPFS](https://ipfs.io/ipfs/bafkreihjb2afrj7vltmekjqwoqacn5rosjtta6xiyfw4n6zlsbbphqvoei) |
| Task Node Documentation | [agtico.github.io/tasknode](https://agtico.github.io/tasknode/) |
| Vision & Positioning | [IPFS](https://ipfs.io/ipfs/bafkreifmsnb52lzeybgruep2z726h3itwzfvbzokqc7tsebwftlsqziemm) |

---

## Contributing

This repo is community-maintained. Contributions welcome:

- **Update metrics:** Pull the latest from the explorer and ledger, update the snapshot
- **Add a project:** Built something on Post Fiat? Add it to [community/projects.md](community/projects.md)
- **Fix an error:** See wrong data? Submit a PR with the correction and source
- **Add a resource:** Wrote a guide, tutorial, or analysis? Add it to [resources/](resources/)

### How to Contribute

1. Fork this repo
2. Make your changes
3. Include the data source for any numeric claims
4. Submit a PR with a short description of what changed and why

### Rules

- All data must be from public, verifiable sources
- No private contributor data (balances, individual rewards, personal info)
- No financial advice or price predictions
- Corrections always welcome — accuracy over ego
- Opt-in only for contributor listings

---

*Post Fiat is its own L1 network — not an XRP token, not an XRP app, not built on XRP mainnet. Same code ancestry, completely independent operation.*
