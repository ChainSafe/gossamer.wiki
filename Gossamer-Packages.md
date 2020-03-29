Gossamer is built with modularity in mind. Gossamer is an implementation of the Polkadot Host, which describes itself as a modular blockchain framework. As a modular blockchain framework, Gossamer implements a modular package architecture that makes it easy for developers to build custom node implementations.

Also, even though all packages within Gossamer are currently being used for the implementation of the Polkadot Host, not all packages are necessarily specific to the Polkadot Host implementation. For the ***most advanced*** users of Gossamer, you could use Gossamer packages to build custom node implementations for blockchain protocols that operate outside the Polkadot ecosystem. 

Gossamer packages can be divided into 5 types:

- [Command Package](#Command-Package) - the `cmd/gossamer` package is used to run node implementations

- [Dot Package](#Dot-Package) - the `dot` package defines shared node logic for node implementations built with Gossamer (ie, `node/gssmr`, `node/ksmcc`, *your custom node*)

- [Service Packages](#Service-PAckages) - packages that define the node services being orchestrated by the `dot` package (`dot/core`, `dot/network`, `dot/rpc`, `dot/state`)

- [Modular Packages](#Modular-Packages) - all other packages used to build node services and other supporting tools, including consensus logic (`lib/babe`, `lib/grandpa`), codec logic (`lib/scale`), etc.

- [Node Packages](#Node-Packages) - packages containing the default configuration parameters for each node implementation (`node/gssmr`, `node/ksmcc`)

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
