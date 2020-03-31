Gossamer is a ***"a modular blockchain framework"***; it was designed with a package architecture that makes it possible for developers to reuse Gossamer packages to build and run custom node services, node implementations, and other supporting tools and services.

Gossamer packages can be categorized into **five package types**:

- **[Command Packages](#Command-Packages)**

    - `cmd/...` - _command packages for running nodes and other services_

- **[Host Node Packages](#Host-Node-Packages)**

    - `dot/.` - _the one and only host node implementation package_

- **[Node Service Packages](#Node-Service-Packages)**

    - `dot/...` - _node service packages for the host node implementation_

- **[Library Packages](#Library-Packages)**

    - `lib/...` - _modular packages used to build nodes and other services_

- **[Node Packages](#Node-Packages)**

    - `node/...` - _configuration packages for official node implementations_

## Command Packages

#### `cmd/gossaamer`

- The **gossamer** package is used to run nodes built with Gossamer.

## Host Node Packages

#### `dot`

- The **dot** package implements the shared base protocol for all node implementations operating within the Polkadot ecosystem. The **dot** package implements the [Host Node](Gossamer-Architecture#host-node); it is the base node implementation for all [Official Nodes](Gossamer-Architecture#official-nodes) and [Custom Nodes](Gossamer-Architecture#custom-nodes) built with Gossamer.

## Node Service Packages

#### `dot/core`

- The **core** package implements the [Core Service](Gossamer-Architecture#Core-Service) -  responsible for block production and finalization (consensus) and processing messages received from the [Network Service](Gossamer-Architecture#Network-Service).

#### `dot/network`

- The **network** package implements the [Network Service](Gossamer-Architecture#Network-Service) - responsible for coordinating network host and peer interactions. It manages peer connections, receives and parses messages from connected peers and handles each message based on its type.

#### `dot/state`

- The **state** package implements the [State Service](Gossamer-Architecture#State-Service) - the source of truth for all chain and node state that is made accessible to all node services.

#### `dot/rpc`

- The **rpc** package implements the [RPC Service](Gossamer-Architecture#RPC-Service) - an HTTP server that handles state interactions.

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

- utilities for managing data directories

## Node Packages

#### `node/gssmr`

- The **gssmr** package includes configuration defaults for the **gssmr** node implementation - an official node implementation for the Gossamer Testnet (see [Official Nodes](Gossamer-Architecture#official-nodes)).

#### `node/ksmcc`

- The **ksmcc** package includes configuration defaults for the **ksmcc** node implementation - an official node implementation for the Kusama Network (see [Official Nodes](Gossamer-Architecture#official-nodes)).