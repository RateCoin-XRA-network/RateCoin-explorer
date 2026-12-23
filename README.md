![Ratecoin Wallet download and staking](assets/ratecoin-wallet-download-staking-app-banner.png)

# RateCoin-explorer: Global Crypto Explorer for Ratecoin XRA

A Node.js and SQLite block explorer that reads on-chain data through direct RPC.

The downloads below are the companion Ratecoin Wallet desktop app for Windows, macOS and Linux.

<p align="center"><a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/blob/HEAD/COPYING"><img src="assets/badge-license.svg" alt="License"></a> <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v2.0.0.5

<p align="center"><a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-Linux64.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`rate-coin-wallet-v2.0.0.5-win.exe`](https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`rate-coin-wallet-v2.0.0.5-macos.dmg`](https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`rate-coin-wallet-v2.0.0.5-Linux64.tar.gz`](https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-Linux64.tar.gz) |


## What this repository does

RateCoin-explorer is the companion block explorer in the RateCoin-XRA-network account. Its README names the project Global Crypto Explorer: a direct-RPC blockchain explorer and analytics engine built with Node.js, Express and Better-SQLite3. It connects to a local daemon over RPC, reads blocks, transactions and addresses from that daemon, and caches the data in an embedded SQLite database so pages load quickly without the memory overhead of older explorer stacks.

The explorer is designed for Bitcoin, Dash, PIVX and fork-based chains, which makes it a fit for Ratecoin (XRA), a standalone Proof-of-Stake chain launched in June 2015. It displays the on-chain record the node has accepted: block height, transaction ids, confirmation counts and addresses. It holds no wallet keys and never touches your wallet.dat file.

An integrated web admin control panel covers node connection settings, custom theme styling and white-label branding. The data comes from the daemon, so the explorer shows what the network accepted rather than what your wallet has downloaded so far. The explorer process holds no keys and writes nothing to wallet.dat, which makes it safe to run beside the wallet on the same machine or on a separate host that reaches the daemon over RPC.

## Who uses it

Holders use the explorer to confirm that a payment reached a block when their wallet has not caught up yet. You can look up an address or a transaction id and compare the result with the wallet list; the guide to checking transactions in Ratecoin-explorer shows the steps and where the confirmation count appears.

Operators use the repository to run their own explorer next to a Ratecoin node. The daemon answers the RPC calls, the explorer stores the results in SQLite and serves the pages from its Express server. No external explorer service is required.

Developers use the code base as a starting point for other fork-based coins. The data layer talks to a standard daemon RPC interface, and the admin panel keeps chain-specific labels and colours in configuration. The repository stays small enough to read in one sitting: the server, the RPC client and the cached data layer sit in src, and the page templates sit in views.

Configuration stays in one file. Copy .env.example to .env, set the daemon RPC host, port and credentials, and restart the service. The example file lists every key the explorer reads, so no other file needs editing for a new chain. The admin panel covers theme and label changes after the first start, and the service unit restarts the server automatically when the machine reboots. Keep the SQLite database in data under a regular backup, because the explorer repopulates it from the daemon when a file is lost.

## Setup

1. Install Node.js 18 or later and a reachable coin daemon with RPC enabled.
2. Clone the repository and open its folder.
3. Copy .env.example to .env and fill in the daemon RPC connection values.
4. Install the dependencies with npm install.
5. Run setup.sh, or start the service through the provided global-crypto-explorer.service unit.
6. Open the explorer in a browser on the port the service listens on.

The exact values for the Ratecoin daemon follow the network defaults: RPC port 35850 and P2P port 35851. Keep the RPC port reachable only from the machine that runs the explorer.

## Contents

- package.json holds the Node.js dependencies and start scripts.
- src holds the Express server, RPC client and SQLite data layer.
- views holds the page templates, and public holds the static assets for themes and branding.
- setup.sh prepares a local installation, and global-crypto-explorer.service runs it as a service.
- .env.example documents the RPC settings the explorer reads.
- data holds the local SQLite database that the explorer fills from the daemon.
- articles holds project notes, including the article about the exchange integration.
- README.md holds the original project description, feature list and table of contents.

## Documentation and license

The original README in this repository describes the feature set in full, including the admin panel, theming and white-label options. Every file in the repository has one job, and the original README names each file and the setting it controls. Read that file first when you connect the explorer to a new chain. For wallet tasks, start with the Ratecoin Wallet download guide, the five sync states guide and the staking setup guide; those pages cover the companion app listed at the top of this page. The project README lists the license as the MIT License. The Ratecoin Wallet source in the main repository is published under the MIT License as well; read the COPYING file there for the full text and copyright notices.
