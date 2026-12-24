# Command line

The commands of `agents-atlas`, their options and exit codes.

```bash
agents-atlas [--version] <command> <repo> [options]
```

| Command | Does |
|---|---|
| [`build`](#build) | Writes the reference site |
| [`inspect`](#inspect) | Prints the repository as a [JSON model](Model) |

`<repo>` is the folder of the marketplace or plugin, or one with [folders outside plugins](Folders-outside-plugins). `agents-atlas <command> --help` shows the built-in
help.

## build

```bash
agents-atlas build path/to/shop-plugins -o site
```

| Option | Meaning |
|---|---|
| `-o`, `--output` | Folder of the site (required), see [Output folder](Output) |
| `--plugin-path` | `NAME=PATH`, as in [`inspect`](#inspect) |
| `--repository` | As in [`inspect`](#inspect) |
| `--config` | As in [`inspect`](#inspect) |
| `--style` | `default`, or a CSS file loaded after the built-in one, see [Styles](Styles) |
| `--site-name` | Title of the site. Default: the name of the marketplace, else of the only plugin, else of the repository folder |
| `--base-url` | Makes every link and asset absolute under this prefix: `http(s)://...` or a path from `/`. Not needed to serve under a sub-path |
| `--guides` | Folder of [guides](Guides); wins over `guides.path` of the configuration file |

Files that could not be used, and guides left out, are listed on stderr, then the number of pages.

## inspect

```bash
agents-atlas inspect path/to/shop-plugins -o model.json
```

Files that could not be used are in `problems`, in the JSON; nothing is written on stderr about them.

| Option | Meaning |
|---|---|
| `-o`, `--output` | Write the JSON to a file instead of stdout |
| `--plugin-path` | `NAME=PATH`: local copy of a [plugin of another repository](External-plugins), repeatable |
| `--repository` | `owner/name`, for links and install commands. Default: the `origin` remote on github.com, when `<repo>` is the root of its git repository |
| `--config` | [Configuration file](Configuration). Default: `agents-atlas.yml` at the root of `<repo>` |

## Exit codes

| Code | Meaning |
|---|---|
| 0 | Success, also when some files were skipped |
| 1 | The output could not be written |
| 2 | Usage error: not a folder, no marketplace, plugin or [folder to read](Folders-outside-plugins), no plugin and nothing to list in the folders, invalid configuration or option, missing guides folder, unusable output folder or style |
