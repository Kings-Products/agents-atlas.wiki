# JSON model

What [`inspect`](CLI#inspect) prints and what the site is built from. The project is on 0.x, so the
format may change between minor versions.

| Key | Content |
|---|---|
| `repository` | `owner/name`, or null |
| `ref` | Commit SHA, or null |
| `marketplace` | `name`, `owner`, `description`, `repository`, `install`; null without a marketplace |
| `plugins` | [Plugins](#plugins), then the [groups of folders](Folders-outside-plugins) |
| `relations` | [Relations](#relations) |
| `problems` | Files that could not be used: `path`, `reason`, `plugin` (set for a plugin of another repository) |

## Plugins

| Key | Content |
|---|---|
| `name`, `namespace` | Name in the marketplace, and the prefix of its items; `namespace` is null for a group of folders |
| `kind` | `folder` for a group of folders; a plugin has no such key |
| `version`, `description` | Text, or null |
| `folder`, `repository`, `external`, `read`, `ref` | Where it is, and whether its files were read. The `folder` of a group is the one that holds all its folders, empty for the root |
| `install`, `updated` | Install command and date of last change, or null |
| `slash_commands`, `skills`, `agents`, `evals` | Lists, below; `slash_commands` is left out when empty |

| Item | Keys |
|---|---|
| Skill | `name`, `description`, `summary`, `phrases`, `steps` (`number`, `title`, `line`), `limits`, `files`, `source`, `updated`, `body`, `evals`, `commands` (`command`, `repository`, `folder`, `url`, `line`, `excerpt`) |
| Slash command | The keys of a skill, and `argument_hint`, `allowed_tools`, `model` |
| Agent | `name`, `description`, `summary`, `model`, `tools` (`service`, `tools`; null means every tool), `inputs`, `outputs`, `limits`, `source`, `updated`, `body`, `evals` |
| Eval | `name`, `description`, `tags`, `prompt`, `graders` (`name`, `type`, `settings`, `text`), `path`, `owner`, `updated` |

## Relations

| Key | Content |
|---|---|
| `from`, `to` | `plugin`, `kind` (`command`, `skill` or `agent`), `name` |
| `kind` | `calls` or `mentions`, see [Calls and mentions](Calls) |
| `file`, `line`, `excerpt` | Where it is written; `line` is 0 when it cannot be told, as for some inline commands |
| `step` | `number` and `title` of the numbered step, or null |

## In Python

`read_repository` returns the same model as objects, with the names of these tables, except that `from` and
`to` of a relation are `source` and `target`. It runs nothing from the repository.

```python
from pathlib import Path

from agents_atlas import read_repository

model = read_repository(Path("path/to/shop-plugins"))
for plugin in model.plugins:
    print(plugin.name, [skill.name for skill in plugin.skills])
```

| Argument | Same as |
|---|---|
| `root` | `<repo>` |
| `repository` | `--repository` |
| `config` | `--config` |
| `plugin_paths` | `--plugin-path`, as a dictionary of names and paths |

It raises `RepositoryError` when there is nothing to list or `plugin_paths` does not fit, and `ConfigError`
for a wrong configuration, including a folder it names that cannot be used.
