# Contributing to Awesome Post Fiat

This repo is community-maintained. Anyone can contribute.

## What to Contribute

- **Metrics updates:** Pull fresh data from the explorer and ledger, update the weekly snapshot
- **New projects:** Built something on Post Fiat? Add it to `community/projects.md`
- **Corrections:** See wrong data? Submit a PR with the correction and your source
- **Resources:** Guides, tutorials, analyses, explainers
- **Tools documentation:** How-tos for the explorer, task node, validator setup

## How to Contribute

1. Fork this repo
2. Create a branch (`git checkout -b update-metrics-may-9`)
3. Make your changes
4. Include the data source for any numeric claims
5. Submit a PR with a short description

## Rules

- **Public sources only.** Every number must be traceable to a public URL, on-chain data, or published document.
- **No private data.** No individual balances, per-recipient rewards, personal information, or de-anonymization attempts.
- **No financial advice.** No price predictions, no "buy this," no earnings promises.
- **Corrections welcome.** If you find an error, fix it. Accuracy over ego.
- **Opt-in only.** The contributors list is voluntary. Never add someone without their consent.
- **Machine-readable when possible.** Update the JSON sidecar alongside the markdown snapshot.

## Updating the Weekly Snapshot

1. Check [explorer.testnet.postfiat.org](https://explorer.testnet.postfiat.org/network/validators) for validator stats
2. Check [github.com/postfiatorg](https://github.com/postfiatorg) for repo activity
3. Query the public ledger (or an index built from it) for contributor and transaction metrics
4. Update `metrics/snapshot-latest.md` and `metrics/snapshot-latest.json`
5. Copy the previous snapshot to `metrics/archive/snapshot-YYYY-MM-DD.md` before overwriting
6. Submit PR with the date range and sources used

## Questions?

Open an issue or ask in the [Post Fiat Discord](https://discord.gg/U6HjgDSmhR).
