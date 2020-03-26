### core service

The core service is responsible for orchestrating consensus and processing messages from peers.

### network service

The network service is responsible for orchestrating network host and peer interactions.

The network service receives a message from a connected peer, parses the message, and then handles the message based on its type.

If the message is a non-status message and we have confirmed the status of the peer, the message will be pushed to the core service to be processed.

### rpc service

The rpc service is responsible for the rpc server.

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