Gossamer packages can be divided into 5 types:

- [Command Package](#Command-Package) - the `cmd/gossamer` package is used to run node implementations

- [Dot Package](#Dot-Package) - the `dot` package defines shared node logic for node implementations built with Gossamer (ie, `node/gssmr`, `node/ksmcc`, *your custom node*)

- [Service Packages](#Service-PAckages) - packages that define the node services being orchestrated by the `dot` package (`dot/core`, `dot/network`, `dot/rpc`, `dot/state`)

- [Modular Packages](#Modular-Packages) - all other packages used to build node services and other supporting tools, including consensus logic (`lib/babe`, `lib/grandpa`), codec logic (`lib/scale`), etc.

- [Node Packages](#Node-Packages) - packages containing the default configuration parameters for each node implementation (`node/gssmr`, `node/ksmcc`)

## Command Package

### `cmd/gossamer`

The `cmd/gossamer` package is used to run node implementations.

## Dot Package

### `dot`

The `dot` package defines shared node logic for node implementations built with Gossamer.

## Service Packages

Service packages define the node services being orchestrated by the `dot` package.

### `dot/core`

The `dot/core` package handles consensus and message processing.

### `dot/network`

The `dot/network` package handles peer-to-peer network interactions.

### `dot/rpc`

The `dot/rpc` package handles state interactions over an HTTP server.

### `dot/state`

The `dot/state` package handles chain storage and node state.

## Modular Packages

| package                   | description |
|-                          |-            |
| `lib/babe`                | BABE implementation |
| `lib/blocktree`           | blocktree implementation |
| `lib/common`              | common types and functions |
| `lib/common/optional`     | common types and functions |
| `lib/common/variadic`     | common types and functions |
| `lib/crypto`              | crypto keypair implementations |
| `lib/crypto/ed25519`      | crypto keypair implementations |
| `lib/crypto/secp256k1`    | crypto keypair implementations |
| `lib/crypto/sr25519`      | crypto keypair implementations |
| `lib/database`            | generic database using badgerDB |
| `lib/grandpa`             | GRANDPA implementation |
| `lib/keystore`            | library for managing keystore |
| `lib/runtime`             | WASM runtime integration using Wasmer |
| `lib/scale`               | SCALE encoding and decoding |
| `lib/services`            | common interface for node services |
| `lib/transaction`         | library for transaction queue |
| `lib/trie`                | modified merkle-patricia trie implementation |
| `lib/utils`               | utilities for managing directories |

### Node Packages

| package           | description |
|-                  |-            |
| `node/gssmr`      | default configuration parameters for gssmr node |
| `node/ksmcc`      | default configuration parameters for ksmcc node |
