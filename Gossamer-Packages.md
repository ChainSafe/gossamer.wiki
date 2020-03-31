Gossamer is a ***"a modular blockchain framework"***; it was designed with a package architecture that makes it possible for developers to reuse Gossamer packages to build and run custom node services, node implementations, and other supporting tools and services.

Gossamer packages can be categorized into **five package types**:

- **[Command Packages](#Command-Packages)**

    - `cmd/...` - _command packages for running nodes and other services_

- **[Host Node Packages](#Host-Node-Packages)**

    - `dot/.` - _the one and only host node implementation package_

- **[Node Service Packages](#Node-Service-Packages)**

    - `dot/...` - _node service packages for the host node implementation_

- **[Library Packages](#Library-Packages)**

    - `lib/...` - _modular packages for building nodes and other services_

- **[Node Packages](#Node-Packages)**

    - `node/...` - _configuration packages for official node implementations_

## Command Packages

#### `cmd/gossaamer`

- The **gossamer package** is used to run nodes built with Gossamer.

## Host Node Packages

#### `dot`

- The **dot package** implements the shared base protocol for all node implementations operating within the Polkadot ecosystem. The **dot package** implements the [Host Node](Gossamer-Architecture#host-node); it is the base node implementation for all [Official Nodes](Gossamer-Architecture#official-nodes) and [Custom Nodes](Gossamer-Architecture#custom-nodes) built with Gossamer.

## Node Service Packages

#### `dot/core`

- The **core package** implements the [Core Service](Gossamer-Architecture#Core-Service) -  responsible for block production and finalization (consensus) and processing messages received from the [Network Service](Gossamer-Architecture#Network-Service).

    - only the **core package** writes to block state
    - only the **core package** writes to storage state
    - the **core package** only reads from network state

#### `dot/network`

- The **network package** implements the [Network Service](Gossamer-Architecture#Network-Service) - responsible for coordinating network host and peer interactions. It manages peer connections, receives and parses messages from connected peers and handles each message based on its type.

    - the **network package** only reads from block state
    - only the **network package** writes to network state

#### `dot/state`

- The **state package** implements the [State Service](Gossamer-Architecture#State-Service) - the source of truth for all chain and node state that is made accessible to all node services.

    - only the **core package** writes to block state
    - only the **core package** writes to storage state
    - only the **network package** writes to network state

#### `dot/rpc`

- The **rpc package** implements the [RPC Service](Gossamer-Architecture#RPC-Service) - an HTTP server that handles state interactions.

    - the **rpc package** only reads from block state
    - the **rpc package** only reads from storage state
    - the **rpc package** only reads from network state

## Library Packages

#### `lib/babe`

- the **babe package** implements BABE

#### `lib/blocktree`

- the **blocktree package** implements blocktree

#### `lib/common`

- the **common package** defines common types and functions

#### `lib/crypto`

- the **crypto package** implements crypto keypairs

#### `lib/database`

- the **database package** is a generic database built with badgerDB

#### `lib/grandpa`

- the **grandpa package** implements GRANDPA

#### `lib/keystore`

- the **keystore package** manages the keystore and includes test keyrings

#### `lib/runtime`

- the **runtime package** implements the WASM runtime using Wasmer

#### `lib/scale`

- the **scale package** implements the SCALE codec

#### `lib/services`

- the **services package** implements a common interface for node services

#### `lib/transaction`

- the **transaction package** is used to manage transaction queues

#### `lib/trie`

- the **trie package** implements a modified merkle-patricia trie

#### `lib/utils`

- the **utils package** is used to manage node and test directories

## Node Packages

#### `node/gssmr`

- The **gssmr package** includes configuration defaults for the "gssmr" node implementation - an official node implementation for the Gossamer Testnet (see [Official Nodes](Gossamer-Architecture#official-nodes)).

#### `node/ksmcc`

- The **ksmcc package** includes configuration defaults for the "ksmcc" node implementation - an official node implementation for the Kusama Network (see [Official Nodes](Gossamer-Architecture#official-nodes)).