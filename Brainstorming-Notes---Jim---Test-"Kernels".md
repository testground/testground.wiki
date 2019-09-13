# Context

These are some brainstorming notes that I made during a personal "mapping exercise" -- to help
guide what initial sets of test cases we should invest time in.

# PL Mission

> We drive breakthroughs in computing and internet technology to push humanity forward.

> Today, we are focused on distributed information systems. There are massive inefficiencies in how we store, locate, and move information. Recent advances have shown how to do things better. We are deploying new systems based on them.

* https://protocol.ai/blog/protocol-labs-creating-new-networks/

# IPFS Roadmap

* https://blog.ipfs.io/78-ipfs-2019-roadmap/
* https://github.com/ipfs/roadmap

# Objectives

* Characterize real-world workloads
* Identify deficiencies
* Scalability
* Different environments
  * Global P2P network / Decentralized Web
  * Datacenter
  * Open Data / GeoData / Global-scale databases / Big Data
  * University / Research / GLAM
  * Workplace
  * Residential / Personal
  * Mobile / Wearable / Embedded
  * IoT
  * Blockchain
  * Machine Learning

# Technology / Team Clusters

* go-ipfs
  * Internal: Steb / Dirk / Adin
* js-ipfs / Decentralized Web
  * Internal: Alan / Alex / David / Lidel / Dietrich
* libp2p
  * Internal: Raul / Jacob / Vasco
* IPFS Cluster
  * Internal: Hector
* Gateway
  * Internal: Hector / MHz
* IPLD
  * Mikeal / Volker / Warpfork / Rod
* peer-base / CRDTs 
  * Jim / David
* Filecoin
  * lots of people
* Research
  * Yiannis

# Difficult problems

* Raw performance
  * Really large data
  * Lots of little data
  * Sparse / long-tail data
  * "Hot" popular data
  * Add / sync / traverse complex data structures
* Networking
  * Latency
  * Lossy networks
  * Offline
  * NATs / Hole Punching
  * Censorship
  * DOS attacks
  * Multicast / ICN / NDN
  * WebRTC
* Security
  * Sybil attacks
  * Timing attacks
  * Impersonation
  * Adversaries
  * Botnets
* Data hierarchies
  * Online / offline
  * Funding model - requester pays vs. publisher pays
  * Cold storage / Filecoin
  * Pinning / Collaborative pinning
  * Repair / Healing / Pinning claims
  * CDN integration
* Robustness / Resiliency
  * Buggy code
  * Heterogeneous clients
* Identity / Trust
  * Decentralized ID
* Privacy
  * Privacy Preserving DHTs
  * VPNs
  * Mix networks

# Kernels / Shared Testbeds

## 1. Package Manager / Reproducible Builds

* npm on IPFS
* Debian / Ubuntu
* Build Docker image
* Distribution
* Publishing
* IPNS
* Goal: [Package Managers](https://github.com/ipfs/roadmap#-package-managers-d1-e5-i3)

## 2. DWeb Publishing

* Pinning
* CDN integration
* Distribution
* Sparse
* Web archiving
* IPNS
* Blogging
* Photos
* Social Media
* Pubsub
* Goal: [Decentralized Web](https://github.com/ipfs/roadmap#-decentralized-web-d2-e4-i3)

## 3. Online / Offline / Mobile / Personal Data

* Textile / Photos
* NATs / Hole Punching
* Identity
* Memex
* Privacy
* Goal: [Encrypted Web](https://github.com/ipfs/roadmap#-encrypted-web-d2-e3-i4)

## 4. Shared Knowledge / Wikipedia / Open Data / Activism

* Pinning
* Censorship resistance
* Distribution
* Shared editing
* Web archiving
* Privacy
* Goal: [Distributed Web](https://github.com/ipfs/roadmap#%EF%B8%8F-distributed-web-d2-e2-i4)
* Goal: [The worlds knowledge becomes accessible through the web](https://github.com/ipfs/roadmap#-the-worlds-knowledge-becomes-accessible-through-the-dweb-d5-e2-i5)

## 5. Scientific Data / Machine Learning / Big Data / GeoData / VR

* Huge amounts of raw data
* Publishing data sets
* Reproducing science
* GeoData
* Filecoin
* Goal: [Large Files](https://github.com/ipfs/roadmap#-large-files-d1-e4-i3)
* Goal: [Data Web](https://github.com/ipfs/roadmap#-data-web-d4-e3-i3)

## 6. Adverserial Torture Test

* cat-and-mouse games
* DDoS resistance
* "Capture the Flag"

## 7. Data Center

* Docker Repository
* Kubernetes
* IPFS Cluster
* Goal: [Interplanetary DevOps](https://github.com/ipfs/roadmap#-interplanetary-devops-d4-e2-i2)

## 8. Mad Science / Decentralized Databases + Computation

* IPLD
* OrbitDB / Ambients
* CRDTs
* Goal: [Interplanetary Web](https://github.com/ipfs/roadmap#-interplanetary-web---mars-2024-d3-e3-i4)
* Goal: [WebOS](https://github.com/ipfs/roadmap#-webos-d5-e2-i3)

## 9. Flexible Networking

* Connectivity magic
  * WebRTC
  * Hole punching
  * Relays
* Packet switching
* Yiannis stuff - ICN / NDN
* Goal: [Sneaker Web](https://github.com/ipfs/roadmap#-sneaker-web-d3-e2-i4)
* Goal: [Packet Switched Web 1](https://github.com/ipfs/roadmap#-packet-switched-web-d3-e2-i3)
* Goal: [Packet Switched Web 2](https://github.com/ipfs/roadmap#%EF%B8%8F-package-switched-web-d4-e2-i2)

## 10. Blockchain

* Filecoin
* Ethereum 2.0
* etc...
