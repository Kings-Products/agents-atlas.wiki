# What is read

The files of a repository that become pages of the site, and the rules to read them.

| Source | Becomes |
|---|---|
| `.claude-plugin/marketplace.json` | The plugins, in its order, and the install commands |
| `.claude-plugin/plugin.json` | A single plugin, or the version and names of a plugin of the marketplace |
| `commands/**/*.md` | A slash command, run as `/plugin:name`; a subfolder adds to the name, as in `db:migrate` |
| `skills/<folder>/SKILL.md` | A skill, with the other files of its folder |
| `agents/**/*.md`, `README.md` aside | An agent, named by its front matter or else its file; a subfolder prefixes the name, as in `review:style` |
| `evals/<name>/prompt.md` and `graders/` | An [eval](Evals) |
| `agents-atlas.yml` | The [configuration](Configuration) |
| `.claude/` and root `skills/`, `agents/`, `commands/`, or the folders of the configuration | [Folders outside plugins](Folders-outside-plugins), whose rules differ in places |
| `git` | Repository name, commit and dates of last change, only when the folder is the root of its git repository |

The `commands`, `skills` and `agents` keys of a marketplace entry or of `plugin.json` are followed.
Listed `commands` (a path, a list, or an object of names with `source` or `content`) replace the
`commands/` folder. A `SKILL.md` at the root of a plugin without a `skills` key or a `skills/` folder is
its one skill. A folder with a `SKILL.md` inside `commands/` is one command, named after the folder.

In one plugin, a second skill, agent or command of the same name is reported and not listed. A skill and
a command of one name are both listed, and reported.

## What is not read

`build` reports on stderr, and `inspect` in the [`problems`](Model) of the JSON.

| Not read | Reported |
|---|---|
| Hooks | No |
| MCP server files, output styles, themes | No |
| Evals with only `case.yaml`, grouped in subfolders, or in another folder than `evals/` | Yes |
| Hidden files and folders, except the [folders outside plugins](Folders-outside-plugins), `__pycache__`, `node_modules`, compiled Python | No |
| Symbolic links | Yes |
| Files that are not UTF-8 or larger than 2,000,000 bytes | Yes |
| Plugins of other repositories, without [`--plugin-path`](External-plugins) | No: listed with no commands, skills or agents |

## Manifests

What cannot be used in a manifest is reported, and the build goes on.

| Case | Result |
|---|---|
| A manifest that is not a readable JSON object | Not read |
| A marketplace entry with no name, or a name listed twice | The entry is left out |
| A `source` that is not a folder of the repository | The plugin is listed with nothing in it |
| `plugin.json` and a `strict: false` entry that both declare components | The plugin is listed with nothing in it, as Claude Code does not load it |
| A component path outside the plugin | Left out |
| A component path without `./` in front | Read |
| A `commands` entry with no name, or without exactly one of `source` and `content` | Left out |

## Front matter

Files are read with YAML 1.2 rules, so `on`, `off`, `yes` and `no` are text. When strict YAML rejects
a front matter, typically a `description` with a colon and a space outside quotes, it is read one
`key: value` per line and the file is reported.

## Trust model

The folder is read, never run: files are data and nothing in them is executed. No model and no network
is used.

The only program started is `git`. Every call switches off `core.fsmonitor` and the hooks path, takes
no optional lock and never fetches.

On the pages, raw HTML and images of your files are not rendered, and only web and mail links are kept.
