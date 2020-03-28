## Package Architecture

Gossamer includes [node implementations](#node-implementations) for major networks within the Polkadot ecosystem, [node services](#node-services) that can be used to build and run node implementations, and a collection of [modular packages](#modular-packages) that can be used to build and run node services and other supporting tools.

### Node Implementations

Gossamer includes node implementations in development for Gossamer Testnet and Kusama Network.

| package           | description |
|-                  |-            |
| `node/gssmr`      | a full node implementation and rpc server for Gossamer Testnet |
| `node/ksmcc`      | a full node implementation and rpc server for Kusama Network |

### Node Services

Gossamer includes node services used to build and run node implementations with a shared base protocol (currently each node implementation uses a set of shared node services that make up the base implementation for the Polkadot Host).

| package           | description |
|-                  |-            |
| `dot/core`        | orchestrate service interactions |
| `dot/network`     | peer-to-peer service using libp2p |
| `dot/rpc`         | optional service for RPC server |
| `dot/state`       | storage service for chain state |

### Modular Packages

Gossamer includes a collection of modular packages used to build and run node services and other supporting tools.

| package           | description |
|-                  |-            |
| `lib/babe`        | BABE implementation |
| `lib/blocktree`   | blocktree implementation |
| `lib/common`      | common types and functions |
| `lib/crypto`      | crypto keypair implementations |
| `lib/database`    | generic database using badgerDB |
| `lib/grandpa`     | GRANDPA implementation |
| `lib/keystore`    | library for managing keystore |
| `lib/runtime`     | WASM runtime integration using Wasmer |
| `lib/scale`       | SCALE encoding and decoding |
| `lib/services`    | common interface for node services |
| `lib/transaction` | library for transaction queue |
| `lib/trie`        | modified merkle-patricia trie implementation |

<b/>

---

<b/>

## Introduction

The modules within the `lib` directory can be used to build services that define each node implementation. Each node implementation built with Gossamer is built using "services" (ie, `node/core`, `node/network`, `node/state`, and `node/rpc`). Each of these node "services" are built using a common interface defined by the `lib/services` module.

The `lib` directory includes modular packages used to build services and other supporting tools, the `dot` directory includes implementation specific service modules, and the `node` directory includes configuration files for each node implementation.

Each service its own package within the `dot` directory:

- `dot/core`
- `dot/network`
- `dot/state`
- `dot/rpc`

Each service uses packages within the `lib` directory. For example, the `dot/core` service uses the following `lib` packages:

- `lib/babe`
- `lib/common`
- `lib/crypto`
- `lib/keystore`
- `lib/runtime`
- `lib/scale`
- `lib/services`
- `lib/transaction`
- `lib/trie`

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