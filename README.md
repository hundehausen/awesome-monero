# Awesome Monero List

A curated list of awesome Monero libraries, tools, and resources. More focused on software projects and tools, rather than general information about Monero.

## Contents

- [Resources](#resources)
- [Wallets](#wallets)
- [Libraries](#libraries)
- [Docker](#docker)
- [Tools](#tools)
- [Nodes](#nodes)
- [Blockchain Explorers](#blockchain-explorers)
- [Built with Monero](#build-with-monero)
- [Mining](#mining)
- [Decentralized Exchanges](#decentralized-exchanges)
- [Atomic Swaps](#atomic-swaps)
- [Merchants](#merchants)
- [Point of Sale](#point-of-sale)
- [Future development](#future-development)
- [Conferences](#conferences)

## Resources

- [Official Website](https://getmonero.org/)
- [Official GitHub](https://github.com/monero-project/monero)
- [Official Twitter](https://twitter.com/monero)
- [Official Reddit](https://www.reddit.com/r/Monero/)
- [Monero Documentation](https://docs.getmonero.org/)
- [Monero Guildes](https://moneroguides.org/)
- [Monero Research Lab](https://github.com/monero-project/research-lab)
- [MoneroResearch.info](https://moneroresearch.info/) - Hosts a collection of research papers relevant to improving Monero

- [Implementing Seraphis](https://raw.githubusercontent.com/UkoeHB/Seraphis/master/implementing_seraphis/Impl-Seraphis-0-0-4.pdf) -  A working document on how Seraphis, a transaction protocol abstraction for p2p electronic cash systems, may be implemented.
- [RandomX](https://github.com/tevador/RandomX) - RandomX is a proof-of-work (PoW) algorithm that is optimized for general-purpose CPUs.

### Books

- [Mastering Monero](https://github.com/monerobook/monerobook) - "Mastering Monero: The future of private transactions" is your guide through the world of Monero, a leading cryptocurrency with a focus on private and censorship-resistant transactions. This book contains everything you need to know to start using Monero in your business or day-to-day life, even if you've never understood or interacted with cryptocurrencies before.
- [monero-book](https://github.com/Cuprate/monero-book) - This book aims to document the Monero protocol. Currently, work is being done to document Monero's consensus rules. This being completed as a part of [Cuprate](https://github.com/Cuprate/cuprate), the Rust Monero node. ([Website](https://monero-book.cuprate.org/))

## Wallets

### Desktop Wallets

- [Monero GUI Wallet](https://getmonero.org/downloads/) - Official desktop wallet
- [Feather Wallet](https://github.com/feather-wallet/feather) ([Website](https://featherwallet.org/)) - Lightweight desktop wallet
- [monero-wallet-generator](https://github.com/moneromooo-monero/monero-wallet-generator) - Self contained offline javacsript Monero wallet generator
- [Cake Wallet](https://github.com/cake-tech/cake_wallet) - Popular iOS and Android wallet and desktop wallet

### Mobile Wallets

- [Cake Wallet](https://github.com/cake-tech/cake_wallet) - Popular iOS and Android wallet and desktop wallet
- [Monerujo](https://github.com/m2049r/xmrwallet) - Popular Android wallet
- [Stack Wallet](https://github.com/cypherstack/stack_wallet) - A multicoin, cryptocurrency wallet 
- [ANONERO](https://anonero.io/) - Hardened wallet with enforced privacy & security for Android (clearnet redirects to onion)
- [Monfluo](https://codeberg.org/Monfluo/monfluo-android) - Pure Monero Android wallet, a maintained fork of Mysu (itself a Monerujo fork)
- [Unstoppable](https://github.com/horizontalsystems/unstoppable-wallet-android) ([Website](https://unstoppable.money/)) - Multi-coin wallet with Monero support for iOS and Android
- [Edge](https://github.com/EdgeApp/edge-react-gui) ([Website](https://edge.app/)) - Multi-coin light wallet with Monero support for iOS and Android

### Other Wallets
- [Monero Subscriptions Wallet](https://github.com/lukeprofits/Monero_Subscriptions_Wallet) - A Monero wallet that automatically pays subscriptions.

## Libraries

### C

- [monero_c](https://github.com/MrCyjaneK/monero_c) - C-compatible wrapper around wallet2_api.h for embedding Monero wallets (used by Flutter/Dart wallets).

### C++

- [lwsf](https://github.com/vtnerd/lwsf) - C++ client for Monero light-wallet (MyMonero-compatible) servers that implements wallet2_api.h.
- [monero-cpp](https://github.com/woodser/monero-cpp) - C++ library for using Monero

### Go

- [go-monero](https://github.com/duggavo/go-monero) - A multi-platform Go library for interacting with Monero servers either on clearnet or not, supporting daemon and wallet RPC, p2p commands and ZeroMQ.
- [go-monero-rpc-client](https://github.com/omani/go-monero-rpc-client) - A go client for the Monero wallet and daemon RPC

### Java

- [monero-java](https://github.com/woodser/monero-java) - Java library for using Monero

### Kotlin

- [monero-wallet-sdk](https://github.com/mollyim/monero-wallet-sdk) - Kotlin Android SDK that embeds wallet2 in a sandboxed service and exposes an async API.

### PHP

- [monerophp](https://github.com/monero-integrations/monerophp) - A Monero library written in PHP by the Monero Integrations team.
- [monero-rpc-php](https://github.com/refring/monero-rpc-php) - Monero daemon and wallet RPC client library written in modern PHP.

### Python

- [monero-python](https://github.com/everoddandeven/monero-python) - Python library for wallet and daemon RPC, with bindings to Monero.

### Rust

- [libmonero](https://github.com/monumexyz/libmonero) - libmonero is a library for the Monero cryptocurrency written in Rust. It is designed to be fast, safe and easy to use.
- [monero-oxide](https://github.com/monero-oxide/monero-oxide) - Family of Rust libraries implementing large parts of the Monero protocol (including FCMP++ work).
- [monero-rpc-rs](https://github.com/monero-rs/monero-rpc-rs) - Async Rust client for Monero daemon and wallet RPC.
- [monero-rs](https://github.com/monero-rs/monero-rs) - Library with support for de/serialization on block data structures and key/address generation and scanning related to Monero cryptocurrency.

### TypeScript

- [monero-ts](https://github.com/woodser/monero-ts) - Monero TypeScript library for Node.js and browsers

## Docker

- [Simple Monerod Docker](https://github.com/sethforprivacy/simple-monerod-docker) - A simple docker image for running a Monero node.
- [Monero Suite](https://github.com/hundehausen/monero-suite) ([Website](https://monerosuite.org)) - Build your personal docker-compose.yml file for Monero services. 
- [Docker-XMRig](https://github.com/metal3d/docker-xmrig) - Xmrig containeried to mine monero cryptocurrency

## Tools

- [Monero Inflation Checker](https://github.com/DangerousFreedom1984/monero_inflation_checker) - Minimal Python tools and educational material for checking inflation in Monero. You can get more information at moneroinflation.com.
- [Monero Vanity Address Generator](https://github.com/hinto-janai/monero-vanity) - Monero vanity address generator for CPUs
- [monero-lws](https://github.com/vtnerd/monero-lws) - Monero Light Wallet Server (scans monero viewkeys and implements mymonero API)
- [psst](https://github.com/Unkn8wn69/psst) - A monero polyseed secret sharing tool using Shamir's Secret Sharing Scheme
## Nodes

- [Monero Node List](https://moneroworld.com/) - A list of public Monero nodes.
- [Monero Node Scanner](https://monerohash.com/nodes-distribution.html) - A tool to scan the Monero network for nodes.
- [monero.fail](https://monero.fail/) - Monero public node aggregator.
- [Monerod-in-Termux](https://github.com/CryptoGrampy/android-termux-monero-node) - Run a Monero Node on Android using Termux
- [check-monero-seed-nodes](https://github.com/plowsof/check-monero-seed-nodes) - A script to check the status of Monero seed nodes
- [Monero Node for Umbrel](https://github.com/deverickapollo/umbrel-monero) - Run a Monero node on your Umbrel personal server.
- [xmr.sh](https://github.com/vdo/xmr.sh) - xmr.sh script wizard sets up a new server running a monero node daemon with Docker compose, with your choice of SSL certificates for your domain, network selection, a Tor hidden service, Grafana dashboard and more.
- [Monero Nodo](https://github.com/MoneroNodo/Nodo) - Software running on a [Monero Nodo](https://moneronodo.com/): Monero Full Node on powerful hardware
- [PiNodeXMR](https://github.com/shermand100/PiNodeXMR) - Monero Node for Single Board Computers with Web Interface and additional tools pre-configured. Self Installing.
- [Monero Ban List](https://github.com/Boog900/monero-ban-list) - A banlist for Monero nodes. These nodes were found displaying behaviour that the normal Monero nodes would not do. The total count of IP addresses hosting nodes showing this behaviour is currently over 1900.

## Blockchain Explorers

- [Onion Monero Blockchain Explorer](https://github.com/moneroexamples/onion-monero-blockchain-explorer) - A Monero blockchain explorer.
- [Moneroblock](https://github.com/duggavo/MoneroBlock) - Decentralized and trustless Monero block explorer
- [monerometrics](https://github.com/nowi333/monerometrics) ([Website](https://monerometrics.net)) - Reorg-aware Monero network observatory: chain reorganizations, orphan blocks, mining-pool centralization (Nakamoto coefficient) and a chain fork visualizer, with a free public API.

## Built with Monero

- [monostr](https://monostr.com) ([Source](https://github.com/schmidt1024/monostr)) - Android nostr client where likes and reposts can carry private Monero tips. On [F-Droid](https://f-droid.org/packages/com.monostr.app/) and [Zapstore](https://zapstore.dev/apps/com.monostr.app).
- [Nerostr](https://github.com/pluja/nerostr) - nostr paid relay, but with monero
- [nullsink](https://nullsink.is) ([Source](https://github.com/nullsink/nullsink)) - Account-less proxy for frontier-model APIs, paid in Monero. Mint a token, fund a single-use subaddress, call the official SDKs. No accounts, no logs.
- [Split My Lunch](https://github.com/AlexAnarcho/split-my-lunch) - Allow co-workers to split the lunch bill in Monero
- [XMR-T3-starter](https://gitlab.com/monero-studio/xmr-t3-starter) - A starter template for a T3 web app with monero-ts. t3-stack: nextjs (react), typescript, tailwind, trpc, prisma also includes: shadcn/ui, monero-ts
- [XMRChat](https://github.com/XMRChat/xmrchat) ([Website](https://xmrchat.com)) - XMRChat is a tip-for-chat application. Users can set up a page and have others send chat messages in exchange for XMR. The application is built with a focus on privacy and security.
## Mining

- [XMRig](https://github.com/xmrig/xmrig) - High performance, open source, cross platform RandomX, CryptoNight and Argon2 CPU/GPU miner
- [Gupax](https://github.com/gupax-io/gupax) ([Website](https://gupax.io)) - A simple GUI for mining Monero on P2Pool, using XMRig.
- [P2Pool](https://github.com/SChernykh/p2pool) - P2Pool is a decentralized Monero mining pool that works by creating a peer-to-peer network of miner nodes.
- [XMRig Proxy](https://github.com/xmrig/xmrig-proxy) - Stratum proxy with Web interface, support for several backup pools, and more.
- [Docker-XMRig](https://github.com/metal3d/docker-xmrig) - Xmrig containeried to mine monero cryptocurrency
- [XMRig for Android](https://github.com/XMRig-for-Android/xmrig-for-android) - ⛏ Mine Monero from your android device 

## Decentralized Exchanges

- [Bisq](https://github.com/bisq-network/bisq) ([Website](https://bisq.network/)) - A decentralized exchange network for trading Monero and other cryptocurrencies.
- [Haveno](https://github.com/haveno-dex/haveno) - A decentralized, peer-to-peer, non-custodial Monero exchange for trading fiat currencies for Monero. This is only the software / protocol. Haveno can run in multiple networks / instances.
- [RetoSwap](https://github.com/retoaccess1/haveno-reto) - The first public haveno network. 
- [Serai](https://github.com/serai-dex/serai) - Serai is a new DEX, built from the ground up, initially planning on listing Bitcoin, Ethereum, DAI, and Monero, offering a liquidity-pool-based trading experience. Funds are stored in an economically secured threshold-multisig wallet.
- [BasicSwapDex](https://github.com/tecnovert/basicswap) ([Website](https://basicswapdex.com/)) - The BasicSwap DEX is a privacy-first and decentralized exchange which features cross-chain atomic swaps and a distributed order book.

## Atomic Swaps

- [XMR to BTC Atomic Swap](https://github.com/comit-network/xmr-btc-swap) - Bitcoin–Monero Cross-chain Atomic Swap
- [ETH-XMR Atomic Swaps](https://github.com/AthanorLabs/atomic-swap) - 💫 ETH-XMR atomic swap implementation
- [eigenwallet](https://github.com/eigenwallet/core) ([Website](https://eigenwallet.org/)) - Monero–Bitcoin DEX based on atomic swaps. Successor to UnstoppableSwap.
- [BCH-XMR-SWAP PoC](https://github.com/PHCitizen/bch-xmr-swap) - A proof of concept for a Bitcoin Cash to Monero atomic swap
- [Farcaster Project](https://github.com/farcaster-project) - Farcaster is a cross-chain atomic swap protocol and implementation who allows to exchange Bitcoin and Monero in a peer-to-peer manner with anyone running a Farcaster node.


## Merchants

- [Monerica](https://monerica.com/) - A directory for a Monero circular economy
- [XMRBazaar](https://xmrbazaar.com/) - P2P marketplace that accepts Monero. It is similar to MoneroMarket and Facebook Marketplace. Messenger for buyer/seller is included with PGP encryption. (still in beta)
- [How to accept Monero without a payment processor](https://pennyops.github.io/guides/accept-monero-no-kyc/) - Guide comparing four self-hosted ways to take XMR (view-only wallet + subaddresses, BTCPay Monero plugin, MoneroPay, payment proofs), with follow-ups on payment proofs, URI/QR codes and view-only watching

## Point of Sale

- [Kasisto](https://github.com/amiuhle/kasisto) - A Monero Point of Sale payment system 
- [Monero Gateway for WooCommerce](https://github.com/monero-integrations/monerowp) - A Monero WooCommerce Plugin for Wordpress 
- [MoneroPay](https://github.com/moneropay/moneropay) - A Monero payment gateway for WooCommerce
- [Monero Merchant](https://github.com/RuiSiang/monero-merchant) - Monero Merchant is a RESTful API wrapper for the official Monero wallet RPC. This project is mainly for merchants who hope to accept Monero as payment.
- [AcceptXMR](https://github.com/busyboredom/acceptxmr) - This library aims to provide a simple, reliable, and efficient means to track monero payments.
- [monerochan-merchant-rpc](https://github.com/spirobel/monerochan-merchant-rpc) - A tool to accept digital cash at your online business.

## Future development

- [Seraphis](https://github.com/UkoeHB/Seraphis) - Seraphis is a privacy-focused transaction protocol for p2p electronic cash systems (e.g. cryptocurrencies).
- [Full chain membership proofs](https://github.com/monero-oxide/monero-oxide/tree/fcmp%2B%2B) - FCMP++, shortened from FCMP+SA+L, short for Full-Chain Membership Proofs + Spend Authorization + Linkability, are an accomplishment of full-set privacy over the existing RingCT protocol used within Monero. Implementation now lives on the `fcmp++` branch of [monero-oxide](https://github.com/monero-oxide/monero-oxide).
- [CARROT](https://github.com/jeffro256/carrot/blob/master/carrot.md) - Cryptonote Address on Rerandomizable-RingCT-Output Transactions: an addressing protocol for the upcoming FCMP++ upgrade to Monero.
- [Cuprate](https://github.com/Cuprate/cuprate) - an upcoming experimental, modern & secure monero node. Written in Rust.
- [wallet3](https://github.com/seraphis-migration/wallet3) - Info and discussions about a hypothetical full 'wallet2' rewrite from scratch 

## Conferences
- [Monero Konferenco](https://www.monerokon.org/) - Monero Konferenco (“MoneroKon”) is an annual meeting of privacy advocates, cypherpunks, researchers, and developers and is designed to disseminate scientific and technical results in privacy-enhancing technologies and distributed systems. Usually in Prague, Czech Republic.
- [Monerotopia](https://monerotopia.com/) - Monero conference usually in Mexico City, Mexico.
