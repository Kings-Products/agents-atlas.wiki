# JSON model

What [`inspect`](CLI#inspect) prints and what the site is built from. The project is on 0.x, so the
format may change between minor versions.

| Key | Content |
|---|---|
| `repository` | `owner/name`, or null |
| `ref` | Commit SHA, or null |
| `marketplace` | `name`, `owner`, `description`, `repository`, `install`; null for a single plugin |
| `plugins` | [Plugins](#plugins), then the [skill folders](Configuration#skill-folders) |
| `relations` | [Relations](#relations) |
| `problems` | `path`, `reason`, `plugin` (set for a plugin of another repository) |

## Plugins

| Key | Content |
|---|---|
| `name`, `namespace` | Name in the marketplace, and the prefix of its items; `namespace` is null for a skill folder |
| `kind` | `folder` for a skill folder; a plugin has no such key |
| `version`, `description` | Text, or null |
| `folder`, `repository`, `external`, `read`, `ref` | Where it is, and whether its files were read |
| `install`, `updated` | Install command and date of last change, or null |
| `skills`, `agents`, `evals` | Lists, below |

| Item | Keys |
|---|---|
| Skill | `name`, `description`, `summary`, `phrases`, `steps` (`number`, `title`, `line`), `limits`, `files`, `source`, `updated`, `body`, `evals`, `commands` (`command`, `repository`, `folder`, `url`, `line`, `excerpt`) |
| Agent | `name`, `description`, `summary`, `model`, `tools` (`service`, `tools`; null means every tool), `inputs`, `outputs`, `limits`, `source`, `updated`, `body`, `evals` |
| Eval | `name`, `description`, `tags`, `prompt`, `graders` (`name`, `type`, `settings`, `text`), `path`, `owner`, `updated` |

## Relations

| Key | Content |
|---|---|
| `from`, `to` | `plugin`, `kind` (`skill` or `agent`), `name` |
| `kind` | `calls` or `mentions`, see [Calls and mentions](Calls) |
| `file`, `line`, `excerpt` | Where it is written |
| `step` | `number` and `title` of the numbered step, or null |
