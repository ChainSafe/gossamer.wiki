Gossamer packages can be divided into 5 types:

- [Command Package](#Command-Package) - the `cmd/gossamer` package used to run node implementations

- [Node Packages](#Node-Packages) - packages containing the default configuration parameters for each node implementation (`node/gssmr`, `node/ksmcc`)

- [Dot Package](#Dot-Package) - the `dot` package defines the shared node implementation logic for all node implementations built with Gossamer (ie, `node/gssmr`, `node/ksmcc`, *a custom node*)

- [Service Packages](#Service-PAckages) - packages that define the node services being orchestrated by the `dot` package (`dot/core`, `dot/network`, `dot/rpc`, `dot/state`)

- [Modular Packages](#Modular-Packages) - all other packages used to build node services and other supporting tools, including consensus logic (`lib/babe`, `lib/grandpa`), codec logic (`lib/scale`), etc.

## Command Package

The **Command Package** (also known as **`cmd`**) is located at `cmd/gossamer`.

The **`cmd`** package is used to run node implementations...

## Node Packages

packages containing the default configuration parameters for each node implementation (`node/gssmr`, `node/ksmcc`)...

Gossamer includes node implementations in development for Gossamer Testnet and Kusama Network.

| package           | description |
|-                  |-            |
| `node/gssmr`      | a full node implementation and rpc server for Gossamer Testnet |
| `node/ksmcc`      | a full node implementation and rpc server for Kusama Network |

## Dot Package

the `dot` package that defines the shared node implementation logic for all official node implementations within the Gossamer repository...

## Service Packages

packages that define the node services being orchestrated by the `dot` package (`dot/core`, `dot/network`, `dot/rpc`, `dot/state`)...

Gossamer includes node services used to build and run node implementations with a shared base protocol (currently each node implementation uses a set of shared node services that make up the base implementation for the Polkadot Host).

| package           | description |
|-                  |-            |
| `dot/core`        | orchestrate service interactions |
| `dot/network`     | peer-to-peer service using libp2p |
| `dot/rpc`         | optional service for RPC server |
| `dot/state`       | storage service for chain state |

## Modular Packages

all other packages used to build node services and other supporting tools, including consensus logic (`lib/babe`, `lib/grandpa`), etc....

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

## ...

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
