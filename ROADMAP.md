# Roadmap

// blockchain-from-scratch

I'm building a minimal blockchain and cryptocurrency in Go to learn how blockchains work from first principles. Each milestone covers one concept. I learn it from a written guide first, then build it in small steps and explain each one back before moving on.

Status: ⬜ not started · 🟡 in progress · ✅ done

---

## 1. Blocks and hashing 🟡

**Goal:** a `Block` type (index, timestamp, data, previous hash, nonce, hash), deterministic serialization, SHA-256 hashing, a genesis block and a chain of linked blocks. Changing any past block breaks every hash after it.

**Guide (Spanish):** [Bloques y hashing](https://claude.ai/artifact/SawLcWU55uP7Vo17EkrC4D). Read; build steps not started yet.

## 2. Proof of Work and difficulty adjustment ⬜

**Goal:** mine blocks by searching for a nonce whose hash meets a target, and adjust the difficulty from the observed block time.

## 3. Chain validation and an HTTP API ⬜

**Goal:** validate a full chain (links, hashes, PoW), and run a node with `net/http` endpoints to mine a block, read the chain and validate it.

## 4. Keys, signatures and addresses ⬜ — deep dive

**Goal:** generate secp256k1 key pairs, sign and verify messages with ECDSA, derive an address from a public key. Cover compressed vs uncompressed keys, signature malleability (low-S), and why an address is a hash and not the key.

**Where it shows up in payments:** wallet custody and signing services, verifying who authorized a transfer, address validation before sending funds.

## 5. Transactions, the UTXO set and the mempool ⬜ — deep dive

**Goal:** signed transactions with inputs and outputs, a UTXO set as the source of balances, double-spend rejection, change outputs, fees, a coinbase reward, and a mempool that miners draw from. Compare UTXO with the account model used by EVM chains.

**Where it shows up in payments:** balance computation, double-spend and replay protection, fee estimation, pending vs confirmed states, and reconciling what an indexer sees with what a ledger says.

## 6. A Merkle tree of transactions ⬜

**Goal:** build a Merkle root over a block's transactions, put it in the block header, and produce and check inclusion proofs.

## 7. P2P nodes and longest-chain consensus ⬜

**Goal:** several nodes that register peers, broadcast blocks and transactions, and resolve forks with the most-work chain rule. Show orphaned blocks and simulate a 51% attack that rewrites history.

## 8. HD wallets: BIP39 and BIP32/BIP44 ⬜ — deep dive

**Goal:** generate a BIP39 mnemonic and seed, derive keys along BIP32/BIP44 paths (hardened and non-hardened), and derive receive addresses from an extended public key without the private key.

**Where it shows up in payments:** one deposit address per customer from an xpub, watch-only servers that never hold private keys, backup and recovery, and derivation paths across chains.

## 9. (Optional) Proof of Stake simulation ⬜

**Goal:** pick validators weighted by stake and compare the result with PoW.

