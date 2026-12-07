# DeFi

An illustrated atlas of decentralized finance and modern cryptography: chains, zero knowledge, post-quantum migration, markets, tokenized assets and resilience. Not financial advice.

**Read it at https://roydsouza.github.io/DeFi/**

## How it's built

The site is built with [Quartz](https://quartz.jzhao.xyz/) from a private Obsidian vault. `scripts/export_vault.py` copies the vault into `content/`: it leaves out the vault's working files and build tools, turns links to unpublished pages into plain text, and refuses to publish if a private reference is left. GitHub Actions builds and deploys on every push to `main`.

```sh
python3 scripts/export_vault.py   # vault -> content/
npx quartz build --serve          # preview at http://localhost:8080
```

Site software: Quartz (MIT, `LICENSE.txt`).
