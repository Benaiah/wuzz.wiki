## Format

[TOML](https://github.com/toml-lang/toml)


## Location

OS  | Path
----|----------------------------
Linux | `~/.config/wuzz/config`
OSX | ?
Windows | ?


## Scheme Proposal

### Sections

#### `global`

Global config values

 - default timeout
 - pretty print
 - ..


#### `[keys]`

Keybinding configuration.

Example:
```toml
# global keys
[keys]

  # global keys
  [keys.global]
  "C-n" = "nextView"
  "C-p" = "prevView"

  # window specific keys
  [keys.responseBody]
  "C-n" = "scrollDown" # overwrites [keys] C-n
```