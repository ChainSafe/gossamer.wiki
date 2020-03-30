Gossamer is an implementation of the Polkadot Host, which is described as "a modular blockchain framework". Gossamer implements a package architecture that makes it possible for developers to reuse Gossamer packages to build custom node services and node implementations.

## Overview

The following packages are specific to Gossamer and official node implementations:

- **cmd** - the `cmd/gossamer` package is used to run node implementations

- **gssmr** - the `node/gssmr` package containing the default configuration parameters for the **gssmr** node implementation

- **ksmcc** - the `node/ksmcc` package containing the default configuration parameters for the **ksmcc** node implementation

- **tests** - the `tests` package is a collection of integration tests for official node implementations

The remaining packages can be used to build custom node services and node implementations and can be categorized into **three package types**:

- [Node Packages](#Node-Packages)

- [Service Packages](#Service-Packages)

- [Library-Packages](#Library-Packages)

## Node Packages

- **dot** - the `dot` package defines shared node logic for node implementations built with Gossamer (ie, `node/gssmr`, `node/ksmcc`, *your custom node*)

## Service Packages

- The **core** package (`dot/core`) handles consensus and message processing.

- The **network** package (`dot/network`) handles peer-to-peer network interactions.

- The **rpc** package (`dot/rpc`) handles state interactions over an HTTP server.

- The **state** package (`dot/state`) handles chain storage and node state.

## Library Packages

- all other packages used to build node services and other supporting tools, including consensus logic (`lib/babe`, `lib/grandpa`), codec logic (`lib/scale`), etc.

| package                   | description |
|-                          |-            |
| `lib/babe`                | BABE implementation |
| `lib/blocktree`           | blocktree implementation |
| `lib/common`              | common types and functions |
| `lib/crypto`              | crypto keypair implementations |
| `lib/database`            | generic database using badgerDB |
| `lib/grandpa`             | GRANDPA implementation |
| `lib/keystore`            | library for managing keystore |
| `lib/runtime`             | WASM runtime integration using Wasmer |
| `lib/scale`               | SCALE encoding and decoding |
| `lib/services`            | common interface for node services |
| `lib/transaction`         | library for transaction queue |
| `lib/trie`                | modified merkle-patricia trie implementation |
| `lib/utils`               | utilities for managing directories |
