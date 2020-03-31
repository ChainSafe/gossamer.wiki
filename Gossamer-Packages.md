Gossamer is a ***"a modular blockchain framework"***; it was designed with a package architecture that makes it possible for developers to reuse Gossamer packages to build and run custom node services, node implementations, and other supporting tools and services.

The packages within the Gossamer repository can be categorized into **five package types**:

- **[Command Packages](#Command-Packages)**

    - `cmd/...` - _commands for running nodes and other services_

- **[Host Node Package](#Host-Node-Package)**

    - `dot/.` - _the host node implementation_

- **[Node Service Packages](#Node-Service-Packages)**

    - `dot/...` - _the node services for the host node implementation_

- **[Library Packages](#Library-Packages)**

    - `lib/...` - _modular packages used to build nodes and other services_

- **[Node Packages](#Node-Packages)**

    - `node/...` - _configuration defaults for official node implementations_

## Command Packages

#### `cmd/gossaamer`

- The **gossamer** package is used to run nodes built with Gossamer.

## Host Node Package

#### `dot`

- The **dot** package implements the shared base protocol for all node implementations.

## Node Service Packages

#### `dot/core`

- The **core** package implements the [Core Service](Gossamer-Architecture#Core-Service) -  responsible for block production and finalization (consensus) and processing messages received from the [Network Service](Gossamer-Architecture#Network-Service).

#### `dot/network`

- The **network** package implements the [Network Service](Gossamer-Architecture#Network-Service) - responsible for coordinating network host and peer interactions. It manages peer connections, receives and parses messages from connected peers and handles each message based on its type.

#### `dot/rpc`

- The **rpc** package implements the [RPC Service](Gossamer-Architecture#RPC-Service) - an implementation of the RPC server that handles state interactions over an HTTP server.

#### `dot/state`

- The **state** package implements the [State Service](Gossamer-Architecture#State-Service) - the source of truth for all chain and node state that is made accessible to all node services.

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

## Node Packages

#### `node/gssmr`

- The **gssmr** package includes the default configuration parameters for the **gssmr** node implementation and represents an official node implementation for the **Gossamer Testnet**.

#### `node/ksmcc`

- the **ksmcc** package includes the default configuration parameters for the **ksmcc** node implementation and represents and official node implementation for the **Kusama Network**.
