Gossamer is a ***modular blockchain framework*** used to build and run node implementations for different blockchain protocols within the Polkadot ecosystem; Gossamer includes a **dot node**, which is what we call a base node implementation from which custom node implementations can be built.

- The ***simplest*** way to use the framework is using the base node implementation with a custom configuration file (see [Configuration](./configuration/) and [Commands](./commands/)).

- The ***more advanced***  way to use the framework is using the base node implementation with a compiled runtime and custom runtime imports (see [Importing a Runtime](./importing-a-runtime/)). 

- The ***most advanced***  way to use the framework is building custom node services or a custom base node implementation (see [Building Node Services](./building-node-services/)).

Understanding [Gossamer Architecture](./gossamer-architecture/) and [Gossamer Packages](./gossamer-packages/) will help anyone looking to use the Gossamer Framework as a more advanced user.