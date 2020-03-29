## Introduction

Gossamer is a blockchain framework used to build and run node implementations for different blockchain protocols within the Polkadot ecosystem.

- The ***simplest*** use of the framework is using the base node implementation with a custom configuration file (see [Get Started](Get-Started) and [Configuration](Configuration)).

- The ***more advanced*** use of the framework is using the base node implementation with a compiled runtime and custom runtime imports (see [Importing a Runtime](Importing-a-Runtime)). 

- The ***most advanced*** use of the framework is building custom node services for the base node implementation or building a custom node implementation (see [Gossamer Packages](Gossamer-Packages)).

## Node Implementations

What are we building with **Gossamer Framework**? In a nutshell, we are building node implementations for different blockchain protocols within the Polkadot ecosystem.

Gossamer provides a base node implementation that can be used for all blockchain protocols within the Polkadot ecosystem and official node implementations for major networks within the Polkadot ecosystem.

### "base" implementation

The **dot** node is the base node implementation; the **dot** node implements a shared base protocol for all blockchains within the Polkadot ecosystem. As the base node implementation, the **dot** node is not complete without the required configuration file, genesis file, compiled runtime, and runtime imports.

### "official" implementations

The **gssmr** node is a node implementation for the **Gossamer Testnet**; it applies a configuration file, genesis file, compiled runtime, and runtime imports to the **dot** node implementation.

The **ksmcc** node is a node implementation for the **Kusama Network**; it applies a configuration file, genesis file, compiled runtime, and runtime imports to the **dot** node implementation.

## Node Services

The services that make up the **dot** node are **core service**, **network service**, **rpc service**, and **state service**. These services adhere to a common interface.

```go=
type Service interface {
	Start() error
	Stop() error
}
```

A service whose `Start` method has not been called, can be discarded without consequence. Any goroutines should be started inside of `Start`. All services can be terminated by calling `Stop`. 

### Core Service

The ***core service*** is responsible for coordinating the consensus and networking layers.

The core service initializes BABE sessions and GRANDPA rounds. Sub-processes produce and validate blocks which are added to the current state. 

### Network Service

The ***network service*** is responsible for orchestrating network host and peer interactions.

The network service receives a message from a connected peer, parses the message, and then handles the message based on its type. If the message is a non-status message and we have confirmed the status of the peer, the message will be pushed to the core service to be processed.

#### `host` submodule

The wrapper for the libp2p host. This component is used to abstract away the details of libp2p and to provide a simple reusable interface for network submodules.

#### `status` submodule

...

#### `gossip` submodule

In order to efficiently gossip messages a node must store information about past messages to effectively determine which messages to propagate and which to ignore.

#### `syncer` submodule

...

### RPC Service

The ***RPC Service*** is responsible for the RPC Server.

The API provided over JSON-RPC relies mostly on the system state, however it also needs to interact with the keystore and be able to submit extrinsics. RPC must be made available over WS as well as HTTP to implement all required endpoints. 

### State Service

The ***State Service*** is the single source of truth. To make this service usable it defines a state API. The API recognizes that some endpoints should only be available to specific services, and thus they are separated into specific interfaces.

Example Interface:

```go=
// Read only
type ROStorageApi interface {
    ExistsStorage(key []byte) bool
    GetStorage(key []byte) []byte
    StorageRoot() common.Hash
    EnumeratedTrieRoot(values [][]byte)
    ... //child storage funcs
}

type StorageApi interface {
    ROStorageApi
    SetStorage(key []byte, value []byte)
    ClearPrefix(prefix []byte)
    ClearStorage(key []byte)
    ... //child storage funcs
}

// Read only
type ROBlockApi interface {
    GetHeader(hash common.Hash)
    GetBlockData(hash common.Hash)
    GetLatestBlock() types.BlockHeader
    GetBlockByHash(hash common.Hash)
    GetBlockByNumber(n *big.Int)
}

type BlockApi interface {
    ROBlockApi
    SetHeader(header type.BlockHeader)
    SetBlockData(hash common.Hash, header type.BlockHeader)
}

type MessageApi interface {
    PushMessage(msg Message)
}

type PeerApi interface {
    GetEventStream() chan<- p2p.Event
    Peers() []PeerInfo
    State() NetworkState
}

type NetworkApi interface {
    // Network
    PeerCount() int
    Peers() []Peer
    Status() string
}
```

This breakdown could be refined further to explicitly allow only read only methods for specific components (eg. Network only reads block state).

## Node Channels

### Block Channels

...

### Message Channels

Messages from the network service are sent to the core service using a message send channel (`msgSend`) and messages sent from the core service to the network service are received using a message receive channel (`msgRec`).

- `coreMsgs` - messages from the core service
- `networkMsgs` - messages from the network service

within the core service:

- `msgSend` - send messages to the network service
- `msgRec` - receive messages from the network service

within the network service:

- `msgSend` - send messages to the core service
- `msgRec` - receive messages from the core service

### Syncer Channels

...
