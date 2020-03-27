### core service

The core service is responsible for orchestrating consensus and processing messages from peers.

### network service

The network service is responsible for orchestrating network host and peer interactions.

The network service receives a message from a connected peer, parses the message, and then handles the message based on its type.

If the message is a non-status message and we have confirmed the status of the peer, the message will be pushed to the core service to be processed.

### rpc service

The rpc service is responsible for the rpc server.