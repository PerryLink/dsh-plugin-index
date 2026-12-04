# PerryLink DSH plugin index

A small [DSH plugin index](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/user/guide/plugin-market.md)
for the PerryLink supply-chain suite. It lists git sources pinned to a commit,
so a package does not need to be on npm first.

## Add it to DSH

1. Enable **Plugins → Experimental plugins → Custom plugin index**.
2. Open **Discover → Add index source**.
3. Paste:

```
https://cdn.jsdelivr.net/gh/PerryLink/dsh-plugin-index@v0.1.2/index.json
```

The index is a static JSON file; update the `commit` in `versions[]` when a
plugin release moves.

## Contents

| Plugin | What it does |
|---|---|
| `dsh-install-audit` | Pre-install report: install hooks, permissions, patch diffs |
| `dsh-install-ledger` | Install/upgrade provenance ledger |
| `dsh-review-lenses` | SQL migration and secret-leak review lenses |
| `dsh-decision-record` | Session → architecture decision record |

`dsh-plugin-ci` is developer tooling, not a runtime plugin, so it is not here.

## License

MIT
