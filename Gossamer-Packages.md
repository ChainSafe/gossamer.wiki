Gossamer is an implementation of the Polkadot Host, which is described as "a modular blockchain framework"; it is designed with a package architecture that makes it possible for Go developers to reuse Gossamer packages to build custom node services and node implementations.

## Overview

The following packages are specific to Gossamer or individual node implementations:

- **cmd/gossamer** - used to run node implementations

- **node/gssmr** - includes the default configuration parameters for the **gssmr** node implementation

- **node/ksmcc** - includes the default configuration parameters for the **ksmcc** node implementation

All other packages within the Gossamer repository can be used to build custom node services and custom node implementations, which can be categorized into **three package types**:

- [Node Packages](#Node-Packages)

- [Node Service Packages](#Node-Service-Packages)

- [Library Packages](#Library-Packages)

## Node Packages

- **dot** - a base node implementation that implements the base protocol for all node implementations operating within the Polkadot ecosystem

## Node Service Packages

- **dot/core** - handles consensus and message processing.

- **dot/network** - handles peer-to-peer network interactions.

- **dot/rpc** - handles state interactions over an HTTP server.

- **dot/state** - handles chain storage and node state.

## Library Packages

- **lib/babe** - BABE implementation

- **lib/blocktree** - blocktree implementation

- **lib/common** - common types and functions

- **lib/crypto** - crypto keypair implementations

- **lib/database** - generic database using badgerDB

- **lib/grandpa** - GRANDPA implementation

- **lib/keystore** - library for managing keystore

- **lib/runtime** - WASM runtime integration using Wasmer

- **lib/scale** - SCALE encoding and decoding

- **lib/services** - common interface for node services

- **lib/transaction** - library for transaction queue

- **lib/trie** - modified merkle-patricia trie implementation

- **lib/utils** - utilities for managing directories
