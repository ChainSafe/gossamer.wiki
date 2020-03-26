Gossamer is a blockchain framework that includes a node implementation for the Gossamer Testnet and node implementations _in development_ for Kusama and Polkadot.

## Prerequisites

install go version `1.13.7`

## Installation

get the [ChainSafe/gossamer](https://github.com/ChainSafe/gossamer) repository:
```
go get -u github.com/ChainSafe/gossamer
```

## Build Gossamer Command

build gossamer node:
```
make gossamer
```

## Run Gossamer Node

initialize gossamer node:
```
./build/bin/gossamer --key alice init
```

start gossamer node:
```
./build/bin/gossamer --key alice
```

## Run Kusama Node

initialize kusama node:
```
./build/bin/gossamer --node ksmcc --key alice init
```

start kusama node:
```
./build/bin/gossamer --node ksmcc  --key alice
```
