## Introduction

Gossamer is a blockchain framework used to build and run node implementations for different blockchain protocols within the Polkadot ecosystem.

- The ***simplest*** use of the framework is using the default node implementation (`dot`) and making adjustments to the configuration file (see [Get Started](Get-Started) and [Configuration](Configuration)).

- The ***more advanced*** use of the framework is using the default node implementation (`dot`) with a custom runtime and a list of runtime imports (see [Importing a Runtime](Importing-a-Runtime)). 

- The ***most advanced*** use of the framework is building custom node services for the default node implementation (`dot`) or a custom node implementation (see [Gossamer Packages](Gossamer-Packages)).

## Architecture

### Node Services

The main architecture of Gossamer is implemented inside of services. The main services are Core, Network, and State. Services adhere to an interface and we make several assumptions about their implementation.

```go=
type Service interface {
	Start() error
	Stop() error
}
```

Services may provide a constructor function. A service whose `Start` method has not be called, can be discarded without consequence. Any goroutines should be initiated inside of `Start` and not before. All services must be terminated by calling `Stop`. 

#### Core Service

The ***Core Service*** is responsible for orchestrating consensus and processing messages from peers. It exists primarily to coordinate the network and consensus layers. The core service initializes BABE sessions and GRANDPA rounds. Sub-processes produce and validate blocks which are added to the current state. 

#### Network Service

The ***Network Service*** is responsible for orchestrating network host and peer interactions. The network service receives a message from a connected peer, parses the message, and then handles the message based on its type. If the message is a non-status message and we have confirmed the status of the peer, the message will be pushed to the core service to be processed.

***`host` submodule***

The wrapper for the libp2p host. This component is used to abstract away the details of libp2p and to provide a simple reusable interface for network submodules.

***`status` submodule***

...

***`gossip` submodule***

In order to efficiently gossip messages a node must store information about past messages to effectively determine which messages to propagate and which to ignore.

***`syncer` submodule***

...

### RPC Service

The ***RPC Service*** is responsible for the RPC Server. The API provided over JSON-RPC relies mostly on the system state, however it also needs to interact with the keystore and be able to submit extrinsics. RPC must be made available over WS as well as HTTP to implement all required endpoints. 

### State Service

The ***State Service*** is the single source of truth. This tracks state that is required by multiple components of the system -- blocks, trie state, network state.

To make this service usable it defines a state API. The API recognizes that some endpoints should only be available to specific services, and thus they are separated into specific interfaces.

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
