# Configuration file

`agents-atlas.yml` at the root of the repository, or any file given with `--config`. It is optional.

```yaml title="agents-atlas.yml"
commands:
  - prefix: shop
    repository: example/shop-cli
    folders:
      stock: commands/stock
    ignore: [help]
exclude:
  - "plugins/*/drafts"

guides:
  path: wiki
  home: 4
```

## Keys

| Key | Content |
|---|---|
| `commands` | [Command rules](#command-rules) |
| `exclude` | Paths from the root left out; `*` also matches `/`, and a folder takes what is inside it |
| `guides` | [Guides](#guides) |

Another key, a value of the wrong type or a file that cannot be read is a usage error (exit code 2).

## Command rules

A rule links the commands of another repository that your skills run, such as `shop stock`.

| Key | Content |
|---|---|
| `prefix` | The words before the command name (required) |
| `repository` | `owner/name` on github.com that holds the commands (required) |
| `folders` | Command name to its folder in that repository; without one the link is the repository |
| `ignore` | Command names that are not listed |

A command is the prefix and one lower case word, in inline code or a code block of a `SKILL.md`. Prose is
not searched. Each command shows on the skill page, on Flow and in the search. The first rule to name a
command wins.

## Guides

Hand-written pages that become part of the site, see [Guides](Guides).

| Key | Content |
|---|---|
| `path` | Folder of Markdown, relative to the configuration file (required). In the repository's `agents-atlas.yml`, a folder inside the repository |
| `home` | Guides shown on Home: `true`, `false` or a number from 1. Default: `4` |
