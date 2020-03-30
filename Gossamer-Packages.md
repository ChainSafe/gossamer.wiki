Gossamer is an implementation of the Polkadot Host, which is described as "a modular blockchain framework". Gossamer implements a package architecture that makes it possible for developers to reuse Gossamer packages to build custom node services and node implementations.

## Overview

Gossamer specific packages:

- **cmd** - the `cmd/gossamer` package is used to run node implementations

Node implementation specific packages:

- **gssmr** - the `node/gssmr` package containing the default configuration parameters for the **gssmr** node implementation

- **ksmcc** - the `node/ksmcc` package containing the default configuration parameters for the **ksmcc** node implementation

The remaining Gossamer packages are modular and can be divided into three package types:

- [Base Nodes](Base Nodes)

    - **dot** - the `dot` package defines shared node logic for node implementations built with Gossamer (ie, `node/gssmr`, `node/ksmcc`, *your custom node*)

- [Node Services](#Node-Services)

    - packages that define the node services being orchestrated by the `dot` package (`dot/core`, `dot/network`, `dot/rpc`, `dot/state`)

    - **core**

    - **network**

    - **rpc**

    - **state**

- [Gossamer Modules](#Gossamer-Modules)

    - all other packages used to build node services and other supporting tools, including consensus logic (`lib/babe`, `lib/grandpa`), codec logic (`lib/scale`), etc.

### Command Package

- The **cmd** package (`cmd/gossamer`) is used to run node implementations.

### Dot Package

- The **dot** package (`dot`) defines the shared node logic for all node implementations built with Gossamer.

### Service Packages

The `dot` directory includes implementation specific service modules. Each node implementation built with Gossamer is built using "services" (ie, `node/core`, `node/network`, `node/state`, and `node/rpc`). Each of these node "services" are built using a common interface defined by the `lib/services` module.

- The **core** package (`dot/core`) handles consensus and message processing.

- The **network** package (`dot/network`) handles peer-to-peer network interactions.

- The **rpc** package (`dot/rpc`) handles state interactions over an HTTP server.

- The **state** package (`dot/state`) handles chain storage and node state.

### Modular Packages

The `lib` directory includes modular packages used to build services and other supporting tools. The modules within the `lib` directory can be used to build services that define each node implementation.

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

### Node Packages

The `node` directory includes configuration files for each node implementation.

| package           | description |
|-                  |-            |
| `node/gssmr`      | default configuration parameters for gssmr node |
| `node/ksmcc`      | default configuration parameters for ksmcc node |
