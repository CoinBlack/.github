# SECURITY WARNING: Unauthorized "Quantum Quasar" Fork (`v30.1.x`)

**Date:** December 2026 *(originally issued July 2026)*  
**Status:** Active Incompatible Fork / Ongoing P2P Disruption  

The Blackcoin More development team is updating its warning regarding an independent, unauthorized fork circulating under the name **Blackcoin Quantum Quasar (Protocol V4 / `v30.1.x`, user-agent `/Blackcoin:30.1.x/`)**.

This software introduces unvetted changes to Blackcoin's protocol rules—including a hybrid Argon2id CPU Proof-of-Work lane and a non-standard post-quantum transaction format—and has **diverged onto an incompatible chain** that does not follow the official Blackcoin Proof-of-Stake mainnet.

### Identified Risks to Users & Node Operators:
1. **Incompatible Chain & Loss of Funds:** Coins moved or "migrated" using Quantum Quasar's non-standard formats do not follow official Blackcoin mainnet rules. Interacting with fork-specific addresses or migration paths can result in a permanent loss of access to your funds, and transactions on the fork are rejected by official wallets, explorers, and exchanges.
2. **Wallet / Data Directory Corruption:** Running the unauthorized binary or Docker image against an existing Blackcoin More data directory can corrupt your local chain state or jeopardize your `wallet.dat`.
3. **P2P Network & Peer-Table Disruption:** Because the fork reuses Blackcoin's network protocol parameters, large clusters of fork nodes attempt to pollute peer address tables (`peers.dat`) and consume connection slots on official nodes.

### Recommended Actions for Users & Operators:
* **Upgrade to Blackcoin More `26.2.2` or `28.4.2`:** Download verified releases exclusively from [github.com/CoinBlack/blackcoin-more](https://github.com/CoinBlack/blackcoin-more) or [blackcoinmore.org](https://blackcoinmore.org). Official releases enforce **Protocol V3.2** block validation and hardened checkpoints, and versions **`26.2.2` and `28.4.2`** include automatic built-in peer protection to keep connection slots and `peers.dat` clean—no extra configuration required.
* **Isolate & Back Up Keys:** If you have ever run the Quantum Quasar software, do not reuse its data directory with your official wallet. Always maintain offline backups of your official `wallet.dat` and keys.

The Blackcoin More development team remains committed to the stability and security of the native Proof-of-Stake chain (running with 100% uptime since 2014). Official infrastructure, ElectrumX servers, DNS seeds, and exchange partners continue to track the legitimate Blackcoin mainnet exclusively.
