# blockchain-from-scratch

A minimal blockchain and cryptocurrency in Go, built step by step to learn how blockchains work from first principles.

> Status: just started. Nothing is implemented yet; see [ROADMAP.md](ROADMAP.md).

## What this lab teaches

// planned, one milestone at a time

- SHA-256 hashing, block structure and why a hash chain makes history tamper-evident
- Proof of Work, mining and difficulty adjustment
- secp256k1 keys, ECDSA signatures and address derivation
- Transactions, the UTXO set and the mempool
- Merkle trees and inclusion proofs
- P2P nodes, longest-chain consensus and a 51% attack simulation
- HD wallets: BIP39 mnemonics and BIP32/BIP44 derivation

It follows the course "Bootcamp de Blockchain y Web3" (Joan Amengual), which builds this in Python. The Go implementation here is my own.

## Architecture

Planned layout (packages appear as milestones land):

```
cmd/node/          HTTP node
cmd/wallet/        key and wallet CLI
internal/block/    block, serialization, hashing
internal/pow/      mining and difficulty
internal/chain/    chain and validation
internal/api/      net/http handlers
internal/keys/     secp256k1, ECDSA, addresses
internal/tx/       transactions, UTXO set, mempool
internal/merkle/   Merkle root and proofs
internal/p2p/      peers, broadcast, consensus
internal/hdwallet/ BIP39, BIP32/44
```

The standard library is used wherever possible. Third-party libraries (secp256k1, BIP32/39) are recorded in ADRs.

## Run it

Requires Go 1.25+.

```sh
go test ./...
```

## Milestones

See [ROADMAP.md](ROADMAP.md).

## Decisions

See [docs/adr/](docs/adr/).

## License

[MIT](LICENSE)
