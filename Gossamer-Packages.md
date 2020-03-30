Gossamer is an implementation of the Polkadot Host, which is described as "a modular blockchain framework"; Gossamer is designed with a package architecture that makes it possible for developers to reuse Gossamer packages to build custom node services and node implementations.

## Internal Packages

The following packages are specific to Gossamer or individual node implementations:

#### `cmd/gossamer`

- the **cmd** package is used to run node implementations

#### `node/gssmr`

- the **gssmr** package includes the default configuration parameters for the **gssmr** node implementation

#### `node/ksmcc`

- the **ksmcc** package includes the default configuration parameters for the **ksmcc** node implementation

## Modular Packages

The remaining packages within the Gossamer repository can be used to build custom node services and custom node implementations, which can be categorized into **three package types**:

- [Node Packages](#Node-Packages) - node implementation packages (the base node implementation)

- [Service Packages](#Service-Packages) - node service packages associated with a base node implementation

- [Library Packages](#Library-Packages) - modular packages for building nodes, node services, and other supporting tools

### Node Packages

#### `dot`

- the **dot** package is the base node implementation for all nodes operating within the Polkadot ecosystem

### Service Packages

#### `dot/core`

- the **core** package is the **core service, which handles consensus and message processing

#### `dot/network`

- the **network** package is the **network service**, which handles peer-to-peer network interactions

#### `dot/rpc`

- the **rpc** package is the **rpc service**, handles state interactions over an HTTP server

#### `dot/state`

- the **state** package is the **rpc service**, handles chain storage and node state.

### Library Packages

#### `lib/babe`

- BABE implementation

#### `lib/blocktree`

- blocktree implementation

#### `lib/common`

- common types and functions

#### `lib/crypto`

- crypto keypair implementations

#### `lib/database`

- generic database using badgerDB

#### `lib/grandpa`

- GRANDPA implementation

#### `lib/keystore`

- library for managing keystore

#### `lib/runtime`

- WASM runtime integration using Wasmer

#### `lib/scale`

- SCALE encoding and decoding

#### `lib/services`

- common interface for node services

#### `lib/transaction`

- library for transaction queue

#### `lib/trie`

- modified merkle-patricia trie implementation

#### `lib/utils`

- utilities for managing directories
