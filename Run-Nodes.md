Gossamer is a blockchain framework that includes a node implementation for the Gossamer Testnet and node implementations _in development_ for Kusama and Polkadot.

## Run Gossamer Node

### Prerequisites

install go version `1.13.7`

### Installation

get the [ChainSafe/gossamer](https://github.com/ChainSafe/gossamer) repository:
```
go get -u github.com/ChainSafe/gossamer
```

### Build Gossamer

build gossamer node:
```
make gossamer
```

## Run Node

initialize gossamer node:
```
./build/bin/gossamer init --key alice
```

start gossamer node:
```
./build/bin/gossamer --key alice
```
