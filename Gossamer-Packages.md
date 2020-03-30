Gossamer is a ***"a modular blockchain framework"***; it was designed with a package architecture that makes it possible for developers to reuse Gossamer packages to build and run custom node services, node implementations, and other supporting tools and services.

The packages within the Gossamer repository can be categorized into **five package types**:

- [Command Packages](#Command-Packages) - `cmd/...`

    - _command-line packages used to run nodes and other services_

- [Node Packages](#Node-Packages) - `dot/.`

    - _node implementation packages (base node implementations)_

- [Node Config Packages](#Node-Config-Packages) - `node/...`

    - _default configuration values for individual node implementations_

- [Node Service Packages](#Node-Service-Packages) - `dot/...`

    - _node service packages associated with a base node implementation_

- [Library Packages](#Library-Packages) - `lib/...`

    - _packages used to build node services and other supporting tools_

## Command Packages

#### `cmd/gossaamer`

- the **gossamer** package is used to run nodes within the Gossamer repository

## Node Packages

#### `dot`

- the **dot** package is the base node implementation for all nodes operating within the Polkadot ecosystem

## Node Config Packages

The following packages are static packages specific to individual node implementations:

#### `node/gssmr`

- the **gssmr** package includes the default configuration parameters for the **gssmr** node implementation

#### `node/ksmcc`

- the **ksmcc** package includes the default configuration parameters for the **ksmcc** node implementation

## Node Service Packages

#### `dot/core`

- the **core** package is the **core service**, which handles consensus and message processing

#### `dot/network`

- the **network** package is the **network service**, which handles peer-to-peer network interactions

#### `dot/rpc`

- the **rpc** package is the **rpc service**, which handles state interactions over an HTTP server

#### `dot/state`

- the **state** package is the **state service**, which handles chain storage and node state

## Library Packages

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
