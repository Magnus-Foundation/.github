<p align="center">
  <a href="https://magnus.foundation">
    <img alt="Magnus" src="https://raw.githubusercontent.com/Magnus-Foundation/.github/main/assets/mark-amber.svg" height="96">
  </a>
</p>

<h1 align="center"><code>[ MAGNUS ]</code></h1>

<p align="center">
  <strong>The settlement layer for stablecoins.</strong><br/>
  EVM Layer 1. Pay gas in any stablecoin. Built for emerging markets.
</p>

<p align="center">
  <a href="https://magnus.foundation">magnus.foundation</a> ·
  <a href="https://docs.magnus.foundation">docs</a> ·
  <a href="https://staccato-explorer.magnus.foundation">explorer</a> ·
  <a href="https://x.com/magnus_chain">@magnus_chain</a>
</p>

---

### `// overview`

Magnus is an EVM-compatible Layer 1 designed for stablecoin payments in emerging markets. Gas is paid in stablecoins. Local payment rails (VietQR, M-Pesa, GCash, UPI, PIX) are first-class. Multi-currency settlement is native.

### `// network`

| Network | Chain ID | Endpoint | Status |
| ------- | -------: | -------- | ------ |
| `Staccato` (Devnet) | `73730` | `staccato-rpc.magnus.foundation` | live |
| `Allegro` (Testnet) | `79941` | (not deployed) | planned |
| `Maestoso` (Mainnet) | `83866` | (not deployed) | planned |

### `// repositories`

| Repo | What it is |
| ---- | ---------- |
| [`magnus`](https://github.com/Magnus-Foundation/magnus) | L1 node software. Rust, built on Reth + Commonware. |
| [`magnus-sdk`](https://github.com/Magnus-Foundation/magnus-sdk) | JavaScript SDK. Chain definitions, custom RPC actions, MIP-20 ABIs. |
| [`magnus-docs`](https://github.com/Magnus-Foundation/magnus-docs) | Protocol and developer documentation source. |
| [`magnus-landing`](https://github.com/Magnus-Foundation/magnus-landing) | Source for `magnus.foundation`. |
| [`blockscout`](https://github.com/Magnus-Foundation/blockscout), [`blockscout-frontend`](https://github.com/Magnus-Foundation/blockscout-frontend) | Block explorer (fork). |
| [`grevm`](https://github.com/Magnus-Foundation/grevm) | Parallel EVM, BlockSTM-style (fork). |
| [`magnus-std`](https://github.com/Magnus-Foundation/magnus-std), [`forge-std`](https://github.com/Magnus-Foundation/forge-std), [`solady`](https://github.com/Magnus-Foundation/solady) | Solidity tooling (forks). |

### `// get involved`

- Read the docs at [`docs.magnus.foundation`](https://docs.magnus.foundation).
- Try the devnet, run a node, or build with the SDK. See [`magnus`](https://github.com/Magnus-Foundation/magnus#getting-started) to get started.
- Follow [`@magnus_chain`](https://x.com/magnus_chain) for shipping notes.
- General contact: [`info@magnus.foundation`](mailto:info@magnus.foundation).
- Security disclosure: [`security@magnus.foundation`](mailto:security@magnus.foundation).
