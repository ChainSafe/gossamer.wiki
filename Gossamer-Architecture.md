## Node Implementations

Gossamer includes a **host node implementation** that implements the base protocol for the Polkadot ecosystem, which allows new node implementations to be built with as little effort as possible. All node implementations within the Gossamer repository are built from the **host node implementation**.

#### Host Node Implementation

The **dot** node is the **host node implementation**; the **dot** node implements a shared base protocol for blockchains within the Polkadot ecosystem.

As the **host node implementation**, the **dot** node is not complete without a configuration file, genesis file, compiled runtime, and runtime imports.

#### Official Node Implementations

The **gssmr** node is an official node implementation for the ***Gossamer Testnet*** - a configuration file, genesis file, compiled runtime, and runtime imports used with the host node implementation.

The **ksmcc** node is an official node implementation for the ***Kusama Network*** - a configuration file, genesis file, compiled runtime, and runtime imports used with the host node implementation.

#### Custom Node Implementations

See [Gossamer Framework](Gossamer-Framework) for more information about building custom node implementations.

## Node Services

The **node services** that make up the **host node implementation**:

- [Core Service](#Core-Service)
- [Network Service](#Network-Service)
- [State Service](#State-Service)
- [RPC Service](#RPC-Service)

Each **node service** adheres to a common interface:

```go=
type Service interface {
	Start() error
	Stop() error
}
```

- All goroutines should start inside `Start`
- All services should terminate upon calling `Stop`
- A service whose `Start` method has not been called can be discarded

### Core Service

The **core service** is responsible for block production and finalization (consensus) and processing messages received from the **network service**; it initializes BABE sessions and GRANDPA rounds and validates blocks and transactions before committing them to the **state service**. 

### Network Service

The **network service** is responsible for coordinating network host and peer interactions. It manages peer connections, receives and parses messages from connected peers and handles each message based on its type. If the message is a non-status message and we have confirmed the status of the connected peer, the message is sent to the **core service** to be processed.

#### Host Submodule

The **host submodule** is a wrapper for the libp2p host. This is used to abstract away the details of libp2p and to provide a simple reusable interface for the network host.

```go=
type host struct {
	ctx        context.Context
	h          libp2phost.Host
	dht        *kaddht.IpfsDHT
	bootnodes  []peer.AddrInfo
	protocolID protocol.ID
}
```

#### Status Submodule

The **status submodule** implements the protocol for the status message exchange.

```go=
type status struct {
	host          *host
	hostMessage   *StatusMessage
	peerConfirmed *sync.Map // map of peer.ID to time.Time
	peerMessage   *sync.Map // map of peer.ID to *StatusMessage
}
```

#### Gossip Submodule

The **gossip submodule** stores information about past messages to effectively determine which messages to propagate and which to ignore.

```go=
type gossip struct {
	host    *host
	hasSeen *sync.Map
}
```

#### Syncer Submodule

The **syncer submodule** tracks requested blocks and coordinates syncing with the **core service**.

```go=
type syncer struct {
	host              *host
	blockState        BlockState
	requestedBlockIDs *sync.Map       // track requested block id messages
	syncChan          chan<- *big.Int // chain synchronization channel
}
```

### State Service

The **state service** is the source of truth for all chain and node state.

_work in progress_

### RPC Service

The **RPC service** is an implementation of the RPC server.

_work in progress_

## Node Channels

_work in progress_

### Block Channels

_work in progress_

### Message Channels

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
