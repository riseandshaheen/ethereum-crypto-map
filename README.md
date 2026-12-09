# Ethereum Cryptography Map

An interactive 3D map of where Ethereum uses cryptography. Select a component to trace its connections and see which cryptographic primitives it uses, what could compromise them, and which safeguards are available or proposed.

## How to read the map

Colours group components by what they do.

- **Execution** runs transactions and updates account and contract state.
- **Consensus** lets validators agree on blocks and finalise them.
- **Data availability** lets nodes use samples to check whether blob data is available. This work spans execution and consensus clients.
- **Ecosystem and networking** shows how wallets, rollups, light clients, bridges and peer networks connect to Ethereum.

## Exposure and mitigation

[PQAI](https://blog.ethereum.org/2026/11/23/pqai-0) covers post-quantum and AI security. The cards describe exposure for each specific use of a primitive.

- **Exposed** means a known attack could defeat that use under certain conditions. For example, Shor’s algorithm would require a sufficiently powerful quantum computer to break elliptic-curve signatures.
- **None identified** means the reviewed sources identify no attack that defeats that use under the stated assumptions. Security margins may still be reduced.

Each card links to its sources. Roadmap proposals can change before they reach mainnet. For the full reference list, open **About this map → View all sources**.

Made by [@riseandshaheen](https://x.com/riseandshaheen) · [Report an error](https://github.com/riseandshaheen/ethereum-crypto-map/issues/new)
