### Overview
Here you will find resources to help facilitate your learning about _Polkadot_, the _Polkadot Host_ (formerly known as the _Polkadot Runtime Enviornment_), and _Gossamer_. Don't worry if you are unfamiliar with these [terms](https://github.com/ChainSafe/gossamer/wiki/Resources/), the resources listed here assume no prior knowledge about them. That being said, it would be helpful to have a basic understanding of existing blockchains such as Bitcoin & Ethereum. 


### Polkadot Network
To start, it would be extremely beneficial to have an understanding of the Polkadot Network. For a high-level introduction to Polkadot, check out the [light paper](https://polkadot.network/Polkadot-lightpaper.pdf). To understand the motivation behind Polkadot's creation and what makes it unique, check out this great blog post: ["A brief summary of everything Substrate and Polkadot"](https://medium.com/polkadot-network/a-brief-summary-of-everything-substrate-and-polkadot-f1f21071499d). While reading this, it would be helpful to note that [Substrate](https://github.com/paritytech/substrate) & [Gossamer](https://github.com/ChainSafe/gossamer) are both implementations of the Polkadot Host. 

### Polkadot Host
[_Please note: the Polkadot Host was formerly called the Polkadot Runtime Enviornment_]

The Polkadot Host plays two important roles within the Polkadot ecosystem.
- It implements the **fundamental components for a blockchain**, such as networking & consensus. These components are not expected to change, and as such, they host part of the blockchain that is expected to change, the Runtime. For more details, check out the section of [Polkadot Host wiki page](https://wiki.polkadot.network/docs/en/learn-polkadot-host).
- It is **a blockchain development framework**. Similiar to Web Development frameworks, like React & Angular, that help developers build Web Applications, implementations of the Polkadot Host help developers build blockchains. 

As mentioned above, both [Substrate](https://github.com/paritytech/substrate) & [Gossamer](https://github.com/ChainSafe/gossamer) are implementations of the Polkadot Host. 

If you're interested in the nitty-gritty technical details, check out the [Polkadot Host specification](https://github.com/w3f/polkadot-spec/blob/master/polkadot-host-spec/polkadot_host_spec.pdf).

### Gossamer
Gossamer is an implementation of the Polkadot Host in Go. To learn more about Gossamer, we recommend the following resources:
- To understand the vision behind Gossamer and how it fits into the Polkadot ecosystem, please read this blog post: ["The Future of Polkadot in Golang: Gossamer"](https://medium.com/chainsafe-systems/the-future-of-polkadot-in-golang-gossamer-3345f0d6143d).
- For a more technical explanation, we recommend watching this [video](https://medium.com/chainsafe-systems/the-future-of-polkadot-in-golang-gossamer-3345f0d6143d).

### Additional Resources
- [General Resources](./general-resources/)
- [Technical Resources](./technical-Resources/)

