<br/>
<div align="center">
  <img alt="Gossamer logo" src="https://github.com/ChainSafe/gossamer/blob/development/docs/assets/gossamer_logo.png" width="500" />
</div>
<div align="center">
  <p><i>Welcome to <b>Gossamer Wiki</b>!</i></p>
</div>
<br/>

## What is Gossamer?

Gossamer is an implementation of the [Polkadot Host](https://github.com/w3f/polkadot-spec) - a blockchain framework used to build and run node implementations for different blockchain protocols within the Polkadot ecosystem.

Gossamer includes official node implementations for major blockchains within the Polkadot ecosystem and makes building node implementations for other blockchains trivial; blockchains built with [Substrate](https://github.com/paritytech/substrate) can plug their compiled runtime into Gossamer to create a node implementation in Go.

## What is Gossamer Wiki?

***Gossamer Wiki*** is an evolving set of documents and resources to help you understand Gossamer, the Polkadot ecosystem, and how to build and run nodes using Gossamer. 

- If you are new to Gossamer and the Polkadot ecosystem, we recommend starting with [this video](https://www.youtube.com/watch?v=nYkbYhM5Yfk) and then working your way through [General Resources](./general-resources/).

- If you are already familiar with Gossamer and the Polkadot ecosystem, or you just want to dive in, head over to [Get Started](Get-Started) to run your first node using Gossamer.

- If you are looking to build a node with Gossamer, check out [Gossamer Framework](./gossamer-framework/) to learn how Gossamer can be used to build and run custom node implementations.

Let us know if if you have any feedback on how we can improve our documentation or if there are any resources you would like to see added. Also, contributions to the wiki are welcome! If you would like to contribute, please follow our [Wiki Guidelines](./wiki-guidelines/).

## What is Gossamer Framework?

Gossamer is a ***modular blockchain framework*** used to build and run node implementations for different blockchain protocols within the Polkadot ecosystem.

- The ***simplest*** way to use the framework is using the base node implementation with a custom configuration file (see [Configuration](./configuration/) and [Commands](./commands/)).

- The ***more advanced***  way to use the framework is using the base node implementation with a compiled runtime and custom runtime imports (see [Importing a Runtime](./importing-a-runtime/)). 

- The ***most advanced***  way to use the framework is building custom node services or a custom base node implementation (see [Building Node Services](./building-node-services/)).

Also, we recommend that you review [Gossamer Architecture](./gossamer-architecture/) and [Gossamer Packages](./gossamer-packages/) and introduce yourself to the core developer team if you are using or planning to use the Gossamer framework as a ***more advanced*** or ***most advanced*** user.

## Table of Contents

- **[Run Nodes](./run-nodes/)**

    - [Get Started](./get-started/)
    - [Configuration](./configuration/)
    - [Commands](./commands/)

- **[Build Nodes](./build-nodes/)**

    - [Gossamer Framework](./gossamer-framework/)
    - [Importing a Runtime](./importing-a-runtime/)
    - [Building Node Services](./building-node-services/)

- **[Architecture](./architecture/)**

    - [Gossamer Architecture](./gossamer-architecture/)
    - [Gossamer Packages](./gossamer-packages/)

- **[Resources](./resources/)**

    - [General Resources](./general-resources/)
    - [Developer Resources](./developer-resources/)

- **[Appendix](./appendix/)**

    - [Integration Tests](./integration-tests/)
    - [SCALE Codec Examples](./scale-codec-examples/)

- **[Wiki Guidelines](./wiki-guidelines/)**

<br/>