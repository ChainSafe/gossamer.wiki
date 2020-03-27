### Prerequisites

install go version `1.13.7`

### Installation

get the [ChainSafe/gossamer](https://github.com/ChainSafe/gossamer) repository:
```
go get -u github.com/ChainSafe/gossamer
```

### Build Command

build gossamer node:
```
make gossamer
```

### Run Node

initialize default node:
```
./bin/gossamer --key alice init
```

start default node:
```
./bin/gossamer --key alice
```

