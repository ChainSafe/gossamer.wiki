## Introduction

Gossamer is a blockchain framework used to build and run node implementations for different blockchain protocols within the Polkadot ecosystem.

- The ***simplest*** use of the framework is using the default node implementation (`dot`) and making adjustments to the configuration file (see [Get Started](Get-Started) and [Configuration](Configuration)).

- The ***more advanced*** use of the framework is using the default node implementation (`dot`) with a custom runtime and a runtime configuration file (see [Importing a Runtime](Importing-a-Runtime)). 

- The ***most advanced*** use of the framework is customizing the default node implementation (`dot`) or building your own node implementation using both internal and external packages.

Gossamer was designed with multiple levels of complexity in mind and is a work in progress but this document should provide enough of an introduction to help you start building your own node implementations to whatever levels of complexity your heart desires.

## Node Services

### core service

The core service is responsible for orchestrating consensus and processing messages from peers.

### network service

The network service is responsible for orchestrating network host and peer interactions.

The network service receives a message from a connected peer, parses the message, and then handles the message based on its type.

If the message is a non-status message and we have confirmed the status of the peer, the message will be pushed to the core service to be processed.

### rpc service

The rpc service is responsible for the rpc server.

## Node Channels

### message channels

Messages from the network service are sent to the core service using a message send channel (`msgSend`) and messages sent from the core service to the network service are received using a message receive channel (`msgRec`).

- `coreMsgs` - messages from the core service
- `networkMsgs` - messages from the network service

within the core service:

- `msgSend` - send messages to the network service
- `msgRec` - receive messages from the network service

within the network service:

- `msgSend` - send messages to the core service
- `msgRec` - receive messages from the core service

## Package Overview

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
