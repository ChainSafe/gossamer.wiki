<br/>
<div align="center">
  <img alt="Gossamer logo" src="https://github.com/ChainSafe/gossamer/blob/development/.github/gossamer_logo.png" width="500" />
</div>
<div align="center">
  <p><i>Welcome to <b>Gossamer Wiki</b>!</i></p>
</div>
<br/>

## What is Gossamer?

Gossamer is an implementation of the [Polkadot Host](https://github.com/w3f/polkadot-spec) - a blockchain framework used to build and run node implementations for different blockchain protocols within the Polkadot ecosystem.

Gossamer includes official node implementations for major blockchains within the Polkadot ecosystem and makes building node implementations for other blockchains trivial; blockchains built with [Substrate](https://github.com/paritytech/substrate) can plug their compiled runtime into Gossamer to create a node implementation in Go.

## What is Polkadot Host?

Gossamer is an implementation of the [Polkadot Host](https://github.com/w3f/polkadot-spec)

> Formally, Polkadot is a replicated sharded state machine designed to resolve the scalability and interoperability among blockchains. In Polkadot vocabulary, shards are called parachains and Polkadot relay chain is part of the protocol ensuring global consensus among all the parachains. The Polkadot relay chain protocol, henceforward called Polkadot protocol , can itself be considered as a replicated state machine on its own. As such, the protocol can be specified by identifying the state machine and the replication strategy.

> From a more technical point of view, the Polkadot protocol has been divided into two parts, the Runtime and
the Host. The Runtime comprises most of the state transition logic for the Polkadot protocol and is designed
and expected to be upgradable as part of the state transition process. The Polkadot Host consists of parts of
the protocol, shared mostly among peer-to-peer decentralized cryptographically-secured transaction systems,
i.e. blockchains whose consensus system is based on the proof-of-stake. The Polkadot Host is planned to be
stable and static for the lifetime duration of the Polkadot protocol.

## What is Gossamer Wiki?

***Gossamer Wiki*** is an evolving set of documents and resources to help you understand Gossamer, the Polkadot ecosystem, and how to build and run nodes using Gossamer. 

- If you are new to Gossamer and the Polkadot ecosystem, we recommend starting with [this video](https://www.youtube.com/watch?v=nYkbYhM5Yfk) and then working your way through [General Resources](./general-resources/).

- If you are already familiar with Gossamer and the Polkadot ecosystem, or you just want to dive in, head over to [Get Started](Get-Started) to run your first node using Gossamer.

- If you are looking to build a node with Gossamer, check out [Gossamer Framework](./gossamer-framework/) to learn how Gossamer can be used to build and run custom node implementations.

Let us know if if you have any feedback on how we can improve our documentation or if there are any resources you would like to see added. Also, contributions to the wiki are welcome! If you would like to contribute, please follow our [Wiki Guidelines](./wiki-guidelines/).

## Table of Contents

- **[Run Nodes](./run-nodes/)**

    - [Get Started](./get-started/)
    - [Configuration](./configuration/)
    - [Commands](./commands/)

- **[Build Nodes](./build-nodes/)**

    - [Gossamer Framework](./gossamer-framework/)
    - [Importing a Runtime](./importing-a-runtime/)
    - [Gossamer Architecture](./gossamer-architecture/)
    - [Gossamer Packages](./gossamer-packages/)

- **[Resources](./resources/)**

    - [General Resources](./general-resources/)
    - [Developer Resources](./developer-resources/)

- **[Appendix](./appendix/)**

    - [Integration Tests](./integration-tests/)
    - [SCALE Codec Examples](./scale-codec-examples/)

- **[Wiki Guidelines](./wiki-guidelines/)**