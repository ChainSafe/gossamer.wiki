## Polkadot

> Formally, Polkadot is a replicated sharded state machine designed to resolve the scalability and interoperability among blockchains. In Polkadot vocabulary, shards are called parachains and Polkadot relay chain is part of the protocol ensuring global consensus among all the parachains. The Polkadot relay chain protocol, henceforward called Polkadot protocol , can itself be considered as a replicated state machine on its own. As such, the protocol can be specified by identifying the state machine and the replication strategy.

## Polkadot Host

> From a more technical point of view, the Polkadot protocol has been divided into two parts, the Runtime and
the Host. The Runtime comprises most of the state transition logic for the Polkadot protocol and is designed
and expected to be upgradable as part of the state transition process. The Polkadot Host consists of parts of
the protocol, shared mostly among peer-to-peer decentralized cryptographically-secured transaction systems,
i.e. blockchains whose consensus system is based on the proof-of-stake. The Polkadot Host is planned to be
stable and static for the lifetime duration of the Polkadot protocol. Gossamer is an implementation of the Polkadot Host.
