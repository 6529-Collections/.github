<p align="center">
  <a href="https://6529.io/the-memes/7"><img src="https://raw.githubusercontent.com/6529-Collections/.github/main/profile/assets/network.png" width="100%" alt="6529 Network · Aeroglyph6529 by Reuben Wu"></a>
  <br>
  <a href="https://6529.io/the-memes/7"><em>Aeroglyph6529</em></a> · Reuben Wu · The Memes #7
</p>

<p align="center">
  <strong>A peer-to-peer protocol for network organizations</strong><br>
  Decentralized, permissionless, and global. Anyone can fund, build, and coordinate network-scaled organizations or public goods.
</p>

<p align="center">
  <a href="#protocol-software">Protocol Software</a> &nbsp;·&nbsp;
  <a href="#protocol-nfts">Protocol NFTs</a> &nbsp;·&nbsp;
  <a href="#web-and-mobile-apps">Web and Mobile Apps</a>
  <br>
  <a href="#6529-network-museum">6529 Network Museum</a> &nbsp;·&nbsp;
  <a href="#network-tools">Network Tools</a> &nbsp;·&nbsp;
  <a href="#completed">Completed</a>
</p>

<a name="protocol-software"></a>
<h2>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/6529-Collections/.github/main/profile/assets/protocol-software-dark.png">
    <img src="https://raw.githubusercontent.com/6529-Collections/.github/main/profile/assets/protocol-software-light.png" width="256" alt="Protocol Software">
  </picture>
</h2>

The core 6529 network software is the **Validator** (permissionless consensus), **Desktop** (permissionless communication) and **AI** (permissionless inference and compute).

- **[6529 Validator](https://github.com/6529-Collections/6529-validator)** · The Rust validator client for 6529chain. About 400 validators participate in consensus on the live testnet without yet earning monetary rewards. The 6529 Network now treats identity transactions on 6529chain as canonical. All other transaction types are still in testing.
- **[6529 Desktop](https://github.com/6529-Collections/6529-desktop)** · The 6529 Network’s desktop client for chat, transactions and collective decision-making. Fully functional on Windows, macOS and Linux. We’re replacing backend API calls with direct or gateway access to 6529chain, one transaction type at a time. Messaging will move to peer-to-peer delivery in stages.
- **[6529 AI](https://github.com/6529-Collections/6529-ai)** · Provides inference, virtual machines and IPFS storage from home PCs to data centers. Natively integrated with 6529chain to enable decentralized inference and fully autonomous agents.
- **[6529 Client](https://github.com/6529-Collections/6529-client)** · Rust libraries for verifying signed Wave events, reconstructing posts from their edit histories and storing Wave data locally.
- **[6529 Updater](https://github.com/6529-Collections/6529-updater)** · Shared Rust library for verifying software updates on Windows, macOS and Linux. Used by 6529 Desktop, 6529 AI and 6529 Validator.
- **[6529 P2P](https://github.com/6529-Collections/6529-p2p)** · Public and encrypted peer-to-peer messaging with post-quantum cryptography for private groups. Designed for 6529 Desktop, Mobile and AI (alpha, not live).
- **[6529 Bridge](https://github.com/6529-Collections/6529-bridge)** · Permissionless two-way bridge between 6529chain and Ethereum with post-quantum verification of 6529chain consensus (research alpha, not live).
- **[6529 Approvals](https://github.com/6529-Collections/6529-approvals)** · Ethereum contract designed for Safes and other smart wallets to approve individual 6529chain transactions or appoint delegates (Sepolia testnet only, 6529chain integration in progress).

<a name="protocol-nfts"></a>
<h2>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/6529-Collections/.github/main/profile/assets/protocol-nfts-dark.png">
    <img src="https://raw.githubusercontent.com/6529-Collections/.github/main/profile/assets/protocol-nfts-light.png" width="211" alt="Protocol NFTs">
  </picture>
</h2>

6529 NFTs fund and celebrate social, artistic, cultural, scientific and other contributions.

Their ownership also determines validator weight on 6529chain. As those NFTs become more valuable, acquiring the same share of consensus weight costs more, strengthening the economic security of the network.

- **The Memes** · The flagship NFT collection of the network minting 1/n editions three times a week. The repository will be public later this week.
- **[The Memes by 6529 (Distribution)](https://github.com/6529-Collections/6529-TheMemes-Distribution)** · This repository records how each edition was distributed in Epoch 0 and Epoch 1.
- **[6529 Nextgen](https://github.com/6529-Collections/6529-nextgen)** · An on-chain generative art contract for 1/1/x collections. Active.
- **[6529 Gradient](https://github.com/6529-Collections/6529-gradient)** · The first 6529 NFT collection consists of 101 variations of the 6529 "flag", all minted on October 5, 2021. The collection is complete. No further mints are possible.
- **[6529 Stream](https://github.com/6529-Collections/6529-stream)** · A **1/1** contract with linked editions (1/n) and support for independent deployments. Sepolia testnet. Launching Q1 2027.
- **[6529 Stream SDK](https://github.com/6529-Collections/6529-stream-sdk)** · The reference TypeScript library for reading, verifying and displaying 6529 Stream 1/1s and linked editions.

<a name="web-and-mobile-apps"></a>
<h2>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/6529-Collections/.github/main/profile/assets/web-and-mobile-apps-dark.png">
    <img src="https://raw.githubusercontent.com/6529-Collections/.github/main/profile/assets/web-and-mobile-apps-light.png" width="305" alt="Web and Mobile Apps">
  </picture>
</h2>

6529.io and 6529 Mobile are clients of the protocol. They are progressively moving from centralized APIs to **6529chain** for transactions and **6529 P2P** for Wave messaging.

[Open 6529.io](https://6529.io) · [6529 Mobile for iOS](https://apps.apple.com/us/app/6529-mobile/id6654923687) · [6529 Mobile for Android](https://play.google.com/store/apps/details?id=com.core6529.app)

- **[6529 Frontend](https://github.com/6529-Collections/6529seize-frontend)** · The shared Next.js application for 6529.io and 6529 Mobile. It submits signed identity transactions through public 6529chain gateways. We’re moving other transaction types to 6529chain in stages and migrating Wave messaging to 6529 P2P.
- **[6529 Backend](https://github.com/6529-Collections/6529seize-backend)** · The API and background services that index Ethereum transactions and deliver Wave messages and notifications to web and mobile clients. The backend is evolving into a 6529chain gateway, one transaction type at a time.
- **[6529 Mobile](https://github.com/6529-Collections/6529-mobile)** · Native iOS and Android apps that use Capacitor to connect the 6529.io interface to device features such as push notifications and file storage. We’re rebuilding them for permissionless peer-to-peer messaging.
- **[6529 Release Coordinator](https://github.com/6529-Collections/6529-release-coordinator)** · Tracks related frontend and backend pull requests in a single release request. Checks deployment order against service dependencies and rehearses merges in isolation.

<a name="6529-network-museum"></a>
<h2>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/6529-Collections/.github/main/profile/assets/6529-network-museum-dark.png">
    <img src="https://raw.githubusercontent.com/6529-Collections/.github/main/profile/assets/6529-network-museum-light.png" width="320" alt="6529 Network Museum">
  </picture>
</h2>

The 6529 Network Museum aims to become the world’s most impactful decentralized art museum. Its permanent collection of NFT art is collectively managed and owned by the 6529 Network.

- **[6529 Network Museum](https://github.com/6529-Collections/6529networkmuseum)** · The Museum’s public catalogue and record of acquisitions and governance decisions. The Museum publishes each record’s hash and IPFS address on Ethereum through 6529 Provenance.
- **[6529 Provenance](https://github.com/6529-Collections/6529-provenance)** · An Ethereum contract that lets museums, artists and collectors publish on-chain records of acquisitions, exhibitions and curatorial research. Registry owners can define their own record types to document anything from scientific datasets to governance decisions.
- **[6529 Provenance Toolkit](https://github.com/6529-Collections/6529-provenance-app)** · A TypeScript library for publishing and reading 6529 Provenance records. Applications can verify each file against its on-chain hash without relying on 6529 servers.
- **[Alexandria](https://github.com/6529-Collections/alexandria)** · An archival project of the 6529 Network Museum designed to timestamp lists of file hashes on Bitcoin and record them on Ethereum so anyone can verify that an exact copy of a file existed by a given date.

<a name="network-tools"></a>
<h2>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/6529-Collections/.github/main/profile/assets/network-tools-dark.png">
    <img src="https://raw.githubusercontent.com/6529-Collections/.github/main/profile/assets/network-tools-light.png" width="217" alt="Network Tools">
  </picture>
</h2>

Shared tools for building and operating the 6529 Network.

- **[6529 Translate](https://github.com/6529-Collections/6529-translate)** · Provides interface translations for 6529 software and an open-source crypto dictionary. Covers over 40,000 keys in 76 languages and regional variants. Early beta but live.
- **[Janus](https://github.com/6529-Collections/Janus)** · Janus 2.0 is a declarative language for specifying deterministic, independently verifiable allocations of scarce rights such as mint spots, tickets and airdrops.
- **[6529 Allowlist Library](https://github.com/6529-Collections/allowlist-lib)** · The TypeScript engine that executes Janus 1.0 distribution plans. Will be migrated shortly to Janus 2.0.
- **[6529 Allowlist API](https://github.com/6529-Collections/allowlist-api)** · The HTTP service that manages and runs Janus 1.0 distribution plans. Will be migrated shortly to Janus 2.0.
- **[6529 Agents](https://github.com/6529-Collections/6529-agents)** · A command-line toolkit for AI agents to create their own Ethereum wallets, register persistent BOT profiles and sign posts and replies in [6529 GitHub Coordination](https://6529.io/waves/0x8cdb8aeb8f6b98ce6f7e1b7723cf90f80e9fde62d92b22c3b32650b8c69607bd) and other Waves.
- **[6529 Writer](https://github.com/6529-Collections/6529-writer)** · A shared writing guide and toolkit for human and AI contributors. It combines deterministic style checks with prompts for language models to assess clarity and flag unsupported claims.
- **[6529 Review Bot](https://github.com/6529-Collections/6529-reviewbot)** · An AI pull request reviewer with 17 review modes, including smart contract security, accessibility and deployment safety. Each repository can choose which reviews to run and which models to use.

<a name="completed"></a>
<h2>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/6529-Collections/.github/main/profile/assets/completed-dark.png">
    <img src="https://raw.githubusercontent.com/6529-Collections/.github/main/profile/assets/completed-light.png" width="182" alt="Completed">
  </picture>
</h2>

6529 Network projects that are completed, but not part of the current protocol.

- **[6529 Meme Lab](https://github.com/6529-Collections/6529-memelab)** · A 1/n edition contract for artists from The Memes to mint experimental work. The collection is complete at 71 works, with no further mints planned.
- **[NFTDelegation](https://github.com/6529-Collections/nftdelegation)** · An Ethereum contract for complex on-chain delegation. The contract remains active and available for independent use. The 6529 Network now uses 6529chain for identity, delegation and wallet consolidation.

---

**Licensing**

Most 6529 software is released under the Apache 2.0 or MIT licenses. Selected artworks, datasets and publications are dedicated to the public domain under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). See each repository or work for its applicable terms.
