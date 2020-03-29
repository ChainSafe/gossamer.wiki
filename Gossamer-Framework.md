## Introduction

Gossamer is a blockchain framework used to build and run node implementations for different blockchain protocols within the Polkadot ecosystem.

- The ***simplest*** use of the framework is using the base node implementation with a custom configuration file (see [Get Started](Get-Started) and [Configuration](Configuration)).

- The ***more advanced*** use of the framework is using the base node implementation with a compiled runtime and custom runtime imports (see [Importing a Runtime](Importing-a-Runtime)). 

- The ***most advanced*** use of the framework is building custom node services for the base node implementation or building a custom node implementation (see [Gossamer Packages](Gossamer-Packages)).

## Nodes

Gossamer includes a base node implementation for all node implementations within the Gossamer repository, allowing for new node implementations to be built with as little effort as possible.

### base implementation

The **dot** node is the base node implementation; the **dot** node implements a shared base protocol for all blockchains within the Polkadot ecosystem. As the base node implementation, the **dot** node is not complete without a configuration file, genesis file, compiled runtime, and runtime imports.

### official implementations

The **gssmr** node is a node implementation for the Gossamer Testnet - a configuration file, genesis file, compiled runtime, and runtime imports used with the base node implementation.

The **ksmcc** node is a node implementation for the Kusama Network - a configuration file, genesis file, compiled runtime, and runtime imports used with the base node implementation.

## Node Services

The **node services** that make up the base node implementation include the following:

- [Core Service](#Core-Service)
- [Network Service](#Network-Service)
- [RPC Service](#RPC-Service)
- [State Service](#State-Service)

Each node service adheres to a common interface:

```go=
type Service interface {
	Start() error
	Stop() error
}
```

A node service whose `Start` method has not been called, can be discarded without consequence. All goroutines should start inside `Start`. All node services should terminate by calling `Stop`. 

### Core Service

The **core service** is responsible for block production and finalization (consensus) and processing messages received from the **network service**; it initializes BABE sessions and GRANDPA rounds and validates blocks and transactions before committing them to the **state service**. 

### Network Service

The **network service** is responsible for coordinating network host and peer interactions. It manages peer connections, receives and parses messages from connected peers and handles each message based on its type. If the message is a non-status message and we have confirmed the status of the connected peer, the message is sent to the **core service** to be processed.

#### Host

The **host** submodule is a wrapper for the libp2p host. This is used to abstract away the details of libp2p and to provide a simple reusable interface for other **network service** submodules.

```
// host wraps libp2p host with network host configuration and services
type host struct {
	ctx        context.Context
	h          libp2phost.Host
	dht        *kaddht.IpfsDHT
	bootnodes  []peer.AddrInfo
	protocolID protocol.ID
}
```

#### Status

The **status** submodule implements the protocol for the status message exchange.

```go=
// status submodule
type status struct {
	host          *host
	hostMessage   *StatusMessage
	peerConfirmed *sync.Map // map of peer.ID to time.Time
	peerMessage   *sync.Map // map of peer.ID to *StatusMessage
}
```

#### Gossip

The **gossip** submodule stores information about past messages to effectively determine which messages to propagate and which to ignore.

```go=
// gossip submodule
type gossip struct {
	host    *host
	hasSeen *sync.Map
}
```

#### Syncer

The **syncer** submodule tracks requested blocks and coordinates syncing with the **core service**.

```go=
// syncer submodule
type syncer struct {
	host              *host
	blockState        BlockState
	requestedBlockIDs *sync.Map // track requested block id messages

	// Chain synchronization channel; send block numbers into this channel when a status message is received with
	// a higher block number than ours
	syncChan chan<- *big.Int
}
```
### RPC Service

The **RPC service** is responsible for the RPC server. The API provided over JSON-RPC relies mostly on the system state, however it also needs to interact with the keystore and be able to submit extrinsics. RPC must be made available over WS as well as HTTP to implement all required endpoints. 

### State Service

The ***State Service*** is the single source of truth. To make this service usable it defines an API. The API recognizes that some endpoints should only be available to specific node services, and thus they are separated into specific interfaces.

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

_work in progress_

### Block Channels

_work in progress_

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

_work in progress_
