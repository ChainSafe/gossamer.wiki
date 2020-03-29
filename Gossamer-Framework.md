## Introduction

Gossamer is a blockchain framework used to build and run node implementations for different blockchain protocols within the Polkadot ecosystem.

- The ***simplest*** use of the framework is using the default node implementation (`dot`) and making adjustments to the configuration file (see [Get Started](Get-Started) and [Configuration](Configuration)).

- The ***more advanced*** use of the framework is using the default node implementation (`dot`) with a custom runtime and a runtime configuration file (see [Importing a Runtime](Importing-a-Runtime)). 

- The ***most advanced*** use of the framework is building your own node implementation or custom services for the default node implementation (`dot`) using Gossamer packages (see [Gossamer Packages](Gossamer-Packages)).

## Architecture

...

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