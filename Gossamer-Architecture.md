## Framework Overview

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

## Package Overview

- **1** package in **cmd** directory

    - **cmd** - `cmd/gossamer/.`

- **5** packages in **dot** directory

    - **dot** - `dot/.`
    - **core** - `dot/core/.`
    - **network** - `dot/network/.`
    - **rpc** - `dot/rpc/.`
    - **state** - `dot/state/.`

- **18** packages in **lib** directory

    - **babe** - `lib/babe/.`
    - **blocktree** - `lib/blocktree/.`
    - **common** - `lib/common/.`
    - **optional** - `lib/common/optional/.`
    - **variadic** - `lib/common/variadic/.`
    - **crypto** - `lib/crypto/.`
    - **ed25519** - `lib/crypto/ed25519/.`
    - **secp256k1** - `lib/crypto/secp256k1/.`
    - **sr25519** - `lib/crypto/sr25519/.`
    - **database** - `lib/database/.`
    - **grandpa** - `lib/grandpa/.`
    - **keystore** - `lib/keystore/.`
    - **runtime** - `lib/runtime/.`
    - **scale** - `lib/scale/.`
    - **services** - `lib/services/.`
    - **transaction** - `lib/transaction/.`
    - **trie** - `lib/trie/.`
    - **utils** - `lib/utils/.`

- **2** packages in **node** directory

    - **gssmr** - `node/gssmr/.`
    - **ksmcc** - `node/ksmcc/.`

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