## Format

[TOML](https://github.com/toml-lang/toml)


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
"C-n" = "nextView"
"C-p" = "prevView"
  # window specific keys
  [keys.responseBody]
  "C-n" = "scrollDown" # overwrites [keys] C-n
```