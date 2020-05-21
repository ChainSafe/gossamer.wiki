_work in progress_

### Accepted formats

```
gossamer [--global-flags] [--local-flags]
```

```
gossamer [--local-flags] [--global-flags] 
```

...

```
gossamer [--global-flags] [command] [--local-flags]
```

```
gossamer [command] [--global-flags] [--local-flags]
```

```
gossamer [command] [--local-flags] [--global-flags]
```

### Invalid formats

_please note that `[--local-flags]` must come after `[command]`_

```
gossamer [--local-flags] [command] [--global-flags] 
```

```
gossamer [--local-flags] [--global-flags] [command] 
```

```
gossamer [--global-flags] [--local-flags] [command] 
```

### Running gossamer


Clone + build gossamer:

```
git clone https://github.com/ChainSafe/gossamer.git
cd gossamer
make gossamer
```

Run an authority node:
```
./bin/gossamer --key alice --roles 4
```

Run a non-authority node:
```
./bin/gossamer --key alice --roles 1
```

To run another node at the same time, either copy the config file found at `node/gssmr/config.toml` and manually update the port and datadir fields:
```
cp node/gssmr/config.toml node/gssmr/bob.toml
# open bob.toml, set port=7002 and datadir=~/.some_other_directory
# set roles=4 to also make bob an authority, or roles=1 for non-authority
./bin/gossamer --key bob --config node/gssmr/bob.toml
```

or run with port, datadir flags:
```
./bin/gossmer --key bob --port 7002 --datadir ~/.some_other_directory --roles 4
```

To run >2 nodes, repeat steps for Bob, choosing a new port and datadir.

Available built-in keys:
```
./bin/gossmer --key alice
./bin/gossmer --key bob
./bin/gossmer --key charlie
./bin/gossmer --key dave
./bin/gossmer --key eve
./bin/gossmer --key fred
./bin/gossmer --key george
./bin/gossmer --key heather
```

To re-initialize a node, use the init subcommand `init`:
```
./bin/gossamer init
./bin/gossamer --key alice --roles 4
```

`init` can be used with the `--datadir` flag, or the config flag to re-initialize a custom datadir:
```
./bin/gossamer --config node/gssmr/bob.toml init
```

