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

skills:
  - path: design-templates

icon: docs/icon.svg

llms: true
```

## Keys

| Key | Content |
|---|---|
| `commands` | [Command rules](#command-rules) |
| `exclude` | Paths from the root left out; `*` also matches `/`, and a folder takes what is inside it |
| `guides` | [Guides](#guides) |
| `icon` | [Icon](#icon) |
| `llms` | `false` leaves out the [text for AI](Output#text-for-ai): `llms.txt`, `llms-full.txt`, the Markdown copies and the pointers to them. Default: `true` |
| `skills` | Folders of skills, see [Folders outside plugins](#folders-outside-plugins) |
| `agents` | Folders of agents, see [Folders outside plugins](#folders-outside-plugins) |
| `slash_commands` | Folders of slash commands, see [Folders outside plugins](#folders-outside-plugins) |

Another key, a value of the wrong type or a file that cannot be read is a usage error (exit code 2).

## Command rules

A rule links the commands of another repository that your skills and slash commands run, such as `shop stock`. The site
calls them scripts. Slash commands of a plugin are read without any rule.

| Key | Content |
|---|---|
| `prefix` | The words before the command name (required) |
| `repository` | `owner/name` on github.com that holds the commands (required) |
| `folders` | Command name to its folder in that repository; without one the link is the repository |
| `ignore` | Command names that are not listed |

A command is the prefix and one lower case word, in inline code or a code block of a `SKILL.md` or a
slash command file. Prose is not searched. Each command shows on the page of the skill or slash command,
on Flow and in the search. The first rule to name a command wins.

## Guides

Hand-written pages that become part of the site, see [Guides](Guides).

| Key | Content |
|---|---|
| `path` | Folder of Markdown, relative to the configuration file (required). In the repository's `agents-atlas.yml`, a folder inside the repository |
| `home` | Guides shown on Home: `true`, `false` or a number from 1. Default: `4` |

## Folders outside plugins

The keys `skills`, `agents` and `slash_commands` each list folders that are in no plugin, see
[Folders outside plugins](Folders-outside-plugins). Each entry has these keys. `commands` is another key,
for the [scripts](#command-rules).

```yaml title="agents-atlas.yml"
skills:
  - path: .claude/skills
    name: Shop
    description: How the shop team handles orders.
```

| Key | Content |
|---|---|
| `path` | Folder of the repository, relative to its root, also with `--config` (required); `.` is the root |
| `name` | Name of the group. Default: the folder's name |
| `description` | Shown on Home, on the page of the group and in the search |

## Icon

`icon` is an image that replaces the Agents Atlas icon in the browser tab and beside the site name.

```yaml
icon: docs/icon.svg
```

| Rule | Detail |
|---|---|
| Format | SVG or PNG; the content must match the extension |
| Size | 50 KB (50,000 bytes) at most |
| Path | Relative to the configuration file. In the repository's `agents-atlas.yml`, a file inside the repository, with no symbolic link |

The image is embedded in the pages and is not a file of the site. In the sidebar it is drawn at 20 by 20
pixels, so a square image that reads well at 16 pixels works best. Give an SVG a `viewBox`: without it, the drawing is
not scaled.

An SVG may have colours for light and dark through `prefers-color-scheme`. Beside the site name they follow
the theme picked on the site; in the browser tab they follow the browser.

A file that is missing, empty, too large or of another format is a usage error (exit code 2) of `build`.
