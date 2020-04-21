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

_please note the location of `[--local-flags]` in relation to `[command]`; `[--local-flags]` must come after `[command]`_

```
gossamer [--local-flags] [command] [--global-flags] 
```

```
gossamer [--local-flags] [--global-flags] [command] 
```

```
gossamer [--global-flags] [--local-flags] [command] 
```

