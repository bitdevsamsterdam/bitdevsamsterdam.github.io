---
layout: post
type: socratic
title: "BitDevs Rotterdam, December 3, 2026"
published: true
---

## BitDevs Rotterdam meeting 033!

It's time for another BitDevs! A big thanks to [Blockrise](https://www.blockrise.com/nl) for sponsoring us with the meeting space. Drinks will be provided, so please ensure you have some dinner beforehand or bring it along to the seminar.

### Thursday, December 3rd, 2026 @ 7PM

Doors open at 6:30PM and we will try to start promptly at 7PM. As a reminder, the ground rules of BitDevs are as follows:

1. No photos, videos, or recordings.
1. [Chatham House Rule](https://en.wikipedia.org/wiki/Chatham_House_Rule): you may
   reiterate the contents of the meeting *without* attribution.

These rules exist so that BitDevs participants can speak freely within the event.

### Agenda

#### Bitcoin Core

- **Recent CVE disclosures**: A batch of security advisories published alongside the 29.5, 30.4/30.5, 31.2/31.3 and 32.1 releases, mostly peer-triggered DoS and memory-exhaustion bugs.
  - **CVE-2026-117350 (Oct 28)**: On non-Linux platforms, a malicious peer can exhaust a node's memory by sending TCP urgent (out-of-band) data.
    - [https://bitcoincore.org/en/2026/10/28/disclose-tcp-oom/](https://bitcoincore.org/en/2026/10/28/disclose-tcp-oom/)
  - **CVE-2026-117349 (Oct 28)**: Announcements keep queuing for paused pre-BIP31 peers, which can stay paused indefinitely and grow memory without bound.
    - [https://bitcoincore.org/en/2026/10/28/disclose-fpausesend-oom/](https://bitcoincore.org/en/2026/10/28/disclose-fpausesend-oom/)
  - **CVE-2026-117346 (Oct 28)**: A miner who prepares thousands of blocks and then triggers a precisely timed short reorg can overflow an undo file and crash the node.
    - [https://bitcoincore.org/en/2026/10/28/disclose-undo-overflow/](https://bitcoincore.org/en/2026/10/28/disclose-undo-overflow/)
  - **CVE-2025-62859 (Nov 10)**: A peer can stall block processing by announcing a compact block with a malleated witness.
    - [https://bitcoincore.org/en/2026/11/10/disclose-cve-2025-62859/](https://bitcoincore.org/en/2026/11/10/disclose-cve-2025-62859/)
  - **CVE-2025-62860 (Nov 10)**: Inbound Tor connections wrongly received `-whitelist` permissions, lifting some DoS and privacy protections for them.
    - [https://bitcoincore.org/en/2026/11/10/disclose-cve-2025-62860/](https://bitcoincore.org/en/2026/11/10/disclose-cve-2025-62860/)
  - **CVE-2025-62861 (Nov 10)**: A reorg can trigger erroneous TRUC (v3) sibling eviction that corrupts the mempool, leaving the node unable to build block templates.
    - [https://bitcoincore.org/en/2026/11/10/disclose-cve-2025-62861/](https://bitcoincore.org/en/2026/11/10/disclose-cve-2025-62861/)
  - **CVE-2026-117348 (Nov 20)**: A peer can stall block and transaction processing by repeatedly announcing an orphan with many missing parents.
    - [https://bitcoincore.org/en/2026/11/20/disclose-orphan-inv-stall/](https://bitcoincore.org/en/2026/11/20/disclose-orphan-inv-stall/)

- **Only monitor `select()` exceptions while connecting (#36716)**: Follow-up hardening after the TCP urgent data bug, so established connections no longer watch the socket exception set, which some platforms keep reporting for unread urgent data.
  - [https://github.com/bitcoin/bitcoin/pull/36716](https://github.com/bitcoin/bitcoin/pull/36716)

- **[Demo] Remove AssumeUTXO (#36598)**: A draft showing what fully removing AssumeUTXO would look like and the simplifications it would unlock, following discussion at the October 2026 Core Dev meeting about the ambiguous trust model of background validation.
  - [https://github.com/bitcoin/bitcoin/pull/36598](https://github.com/bitcoin/bitcoin/pull/36598)

#### Testnet 5

- **BIP-95: Testnet 5**: A new test network replacing Testnet 4 that drops the 20-minute minimum-difficulty exception, whose constant exploitation caused frequent small reorgs, and enforces the BIP-54 consensus cleanup rules from block 1.
  - [https://github.com/bitcoin/bips/blob/master/bip-0095.md](https://github.com/bitcoin/bips/blob/master/bip-0095.md)

- **Testnet 5 launch**: Anthony Towns announced mining of the Testnet 5 genesis block timed to a mainnet difficulty retarget, and invited hashrate to help bootstrap the network through a 0%-fee solo-mining pool.
  - [https://gnusha.org/pi/bitcoindev/avINnoG-1r242rAw@erisian.com.au/](https://gnusha.org/pi/bitcoindev/avINnoG-1r242rAw@erisian.com.au/)

#### Mining

- **Stratum Local**: A draft BIP and reference implementation for home miners to mine directly against their own Bitcoin Core node over a LAN, using a compact binary protocol on top of Core's mining IPC instead of Stratum V1's JSON or the WAN-oriented handshakes of Stratum V2 and DATUM; it already runs on Bitaxe and ASIC hardware.
  - [https://delvingbitcoin.org/t/stratum-local-a-binary-local-mining-protocol-for-home-miners-and-lans/3146](https://delvingbitcoin.org/t/stratum-local-a-binary-local-mining-protocol-for-home-miners-and-lans/3146)

#### Wallets and privacy

- **Silent payments for Electrum**: Following an Electrum plugin for sending to silent payment addresses, spscand is a new scanner that detects incoming BIP-352 payments from your own node or BIP-352 filters, without asking any server about your addresses or transactions.
  - [https://delvingbitcoin.org/t/silent-payments-for-electrum/3078](https://delvingbitcoin.org/t/silent-payments-for-electrum/3078)

#### Post-quantum

- **NAEST: watch-only wallets and stealth addresses for post-quantum Bitcoin**: A research proposal that extends the AES-based FAEST signature scheme with a nested AES evaluation, so a watch-only device can derive child public keys from a viewing key while spending still needs the secret key, plus a variant that supports stealth addresses.
  - [https://delvingbitcoin.org/t/introducing-naest-watch-only-wallets-and-stealth-addresses-for-post-quantum-bitcoin/3139](https://delvingbitcoin.org/t/introducing-naest-watch-only-wallets-and-stealth-addresses-for-post-quantum-bitcoin/3139)

- **NSA: immediate actions to push toward post-quantum**: The NSA urges owners, operators and vendors of National Security Systems to immediately accelerate their move to post-quantum cryptography, citing recent discoveries that frontier AI companies disclosed to the government, while stating these do not present an immediate, widespread threat to cryptography in use.
  - [https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF](https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF)

#### Lightning Network

- **LNbits: stop your servers**: Following a wave of attacks, LNbits urged all users to shut down their servers immediately until a set of security patches is released.
  - [https://x.com/lnbits/status/2119428804951048237](https://x.com/lnbits/status/2119428804951048237)

- **Who patches the Lightning Network?**: By matching announced feature bits against implementation source code across 814 daily gossip snapshots from 2023 to 2026, this paper finds that nodes upgrade on release and app-store platform schedules (such as Umbrel) rather than in response to security disclosures.
  - [https://arxiv.org/abs/2610.30350](https://arxiv.org/abs/2610.30350)

#### Legal

- **Peraire-Bueno brothers acquitted**: A US judge acquitted the MIT-educated brothers accused of draining about $25 million from Ethereum MEV bots in 12 seconds, ruling prosecutors had not proven a material misrepresentation for wire fraud.
  - [https://www.reuters.com/legal/government/us-judge-clears-mit-educated-brothers-25-million-cryptocurrency-heist-charges-2026-11-16/](https://www.reuters.com/legal/government/us-judge-clears-mit-educated-brothers-25-million-cryptocurrency-heist-charges-2026-11-16/)

#### Community

- Want to submit a discussion topic? Open an issue or PR at [https://github.com/bitdevsamsterdam/bitdevsamsterdam.github.io](https://github.com/bitdevsamsterdam/bitdevsamsterdam.github.io)
