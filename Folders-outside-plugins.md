# Folders outside plugins

Skills, agents and slash commands do not need a plugin to be on the site. Use folders when:

- a project keeps them in its `.claude/` folder,
- a repository only gathers skills or agents, with no manifest,
- a repository of plugins also has templates or a `.claude/` folder of its own.

The folders that share a name make a **group**. A group is shown where a plugin is shown: Home, the
sidebar, a page of its own, the Flow filter and the search. It cannot be installed, so it has no install
command, version or manifest. A site calls its groups folders, or skill folders when they hold only
skills.

## Starting points

| The repository has | What is listed |
|---|---|
| `.claude-plugin/marketplace.json` | The plugins of the marketplace |
| Else `.claude-plugin/plugin.json` | That plugin |
| `skills`, `agents` or `slash_commands` in the [configuration](Configuration#folders-outside-plugins) | Those folders, after the plugins when there are any |
| Neither file, and none of those three keys, or only empty ones | The usual folders |

A repository with a marketplace or a `plugin.json` never looks for the usual folders: name them in the
configuration to list them.

## Without a configuration

The folders that exist, of these:

| Group | Folders |
|---|---|
| `.claude` | `.claude/skills`, `.claude/agents`, `.claude/commands` |
| The name of the repository folder | `skills`, `agents`, `commands` |

A file of the root `commands/` needs front matter, since a folder of that name may hold something else.
A file without it is reported and not listed.

In a repository folder that is itself called `.claude`, with root folders too, the first group is
`.claude/.claude`.

```text
shop-kit/
  .claude/
    agents/refund-checker.md
    commands/open-orders.md
    skills/refund-order/SKILL.md
  skills/
    packing-list/SKILL.md
```

```bash
agents-atlas build path/to/shop-kit -o site
```

```text
9 pages written to site
```

The site has two groups, as long as the agent has a `name` and a `description`: `.claude`, with one command, one skill and one agent, and `shop-kit`, with one
skill.

## With a configuration

A configuration names any folder of the repository. Here the team keeps its files under its own names.

```text
shop-team/
  agents-atlas.yml
  playbooks/
    refund-order/SKILL.md
    track-order/SKILL.md
  reviewers/
    README.md
    payments/refund-checker.md
  shortcuts/
    orders/track.md
```

```yaml title="agents-atlas.yml"
skills:
  - path: playbooks
    name: Shop
    description: How the shop team handles orders.
agents:
  - path: reviewers
    name: Shop
slash_commands:
  - path: shortcuts
    name: Shop
```

```markdown title="playbooks/refund-order/SKILL.md"
---
name: refund-order
description: Refunds an order after checking the policy. Use when the user says "refund this order".
---

## 1. Check the order

Launch the `refund-checker` agent with the order number.
Then run `/orders:track` to confirm nothing is on the way.
```

```bash
agents-atlas build path/to/shop-team -o site
```

```text
8 pages written to site
```

| On the site | Shows |
|---|---|
| Home | 1 folder, 1 command, 2 skills and 1 agent, and the group `Shop` with its description |
| `folders/Shop.html` | Map, commands, skills, agents and permissions |
| `commands/orders-track.html` | How to call it: `/orders:track` |
| `skills/refund-order.html` | The `refund-checker` agent it calls in step 1 |
| `agents/refund-checker.html` | Called by `refund-order`. The subfolder `payments` is not part of its name |
| Flow | A solid line from `refund-order` to `refund-checker`, and with "Show mentions" a dashed one to `orders:track`, a [mention](Calls) |

The site is named after the repository folder.

## What is read of a folder

| Key | Read |
|---|---|
| `skills` | Its direct subfolders with a `SKILL.md` |
| `agents` | The `.md` files at any depth, `README.md` and `SKILL.md` left out |
| `slash_commands` | As the `commands/` folder of a plugin: the file names the command, and a subfolder adds a `:` segment |

The command of a group is typed `/name`; the one of a plugin, `/plugin:name`.

An agent is named by the `name` of its front matter, whatever the subfolder. A file that Claude Code would
skip is not listed and is reported:

| Agent file | Listed |
|---|---|
| No `name`, such as notes kept beside the agents | No |
| Front matter that does not open on the first line | No |
| A `name` that starts with `-`, has a `:` or is longer than 256 characters | No |
| A `name` and no `description` | No |
| Front matter that is not valid YAML | Yes, read one `key: value` per line. Claude Code skips it, so fix it |

## Several folders in one group

Entries with the same `name` are one group, one folder for each key at most. Without `name`, the group is
named after the folder, and `.` after the repository folder. A `description` on one entry is enough.

## Next to plugins

In a repository of plugins, add the folders to the configuration. The plugins come first.

```yaml title="agents-atlas.yml"
skills:
  - path: templates
```

The site has the plugins of the marketplace and the skill folder `templates`. A `.claude/` folder of the
same repository is left out until the configuration names it.

## Any other layout

A folder the tool does not look for is not found:

```text
shop-library/
  categories/
    delivery/courier.md
    delivery/notes.md
    payments/invoice-writer.md
    payments/refund-checker.md
```

```text
agents-atlas: no .claude-plugin/marketplace.json nor .claude-plugin/plugin.json in /path/to/shop-library, no folder in agents-atlas.yml, and none of .claude/skills, .claude/agents, .claude/commands, skills, agents, commands
```

Name it in the configuration. One entry takes every category into one group:

```yaml title="agents-atlas.yml"
agents:
  - path: categories
    name: Specialists
```

```bash
agents-atlas build path/to/shop-library -o site
```

```text
agents-atlas: categories/delivery/notes.md: no name in its front matter, so it is not listed as an agent
7 pages written to site
```

One entry per category makes one group each:

```yaml title="agents-atlas.yml"
agents:
  - path: categories/delivery
  - path: categories/payments
```

A `path` is one folder: `*` does not work in it.

## Names and duplicates

| Case | Result |
|---|---|
| The name of a group is the name of a plugin, or one key has it twice | Usage error (exit code 2): set another `name` |
| Two different descriptions for one group | Usage error (exit code 2): keep one |
| A path listed twice in one key | Usage error (exit code 2): keep one of the entries |
| The path is missing, is not a folder, leaves the repository or goes through a link | Usage error (exit code 2) |
| A skill, agent or command file that a plugin or an earlier group already lists | Not repeated, and reported |
| Two skills, two agents or two commands of one group with one name | The first is listed, the other reported |
| A skill and a command of one group with one name | The command is not listed, as Claude Code runs the skill |
| One name in two groups | Both are listed; each page takes its group's name in front, see [Output folder](Output) |
| A group with nothing left to list | Left out, and reported |
| No plugin, and no group with something to list | Usage error (exit code 2) |

## Limits

| Limit | Detail |
|---|---|
| Names across groups | An item names only the items of its own group, and those of a plugin as `plugin:name`. A plugin cannot name an item of a group |
| Evals | Not read from a folder |
| Skills | Only the direct subfolders of a `skills` folder |
| Paths | Inside the repository, also with `--config`; symbolic links are not followed |
| [`exclude`](Configuration#keys) | Applies to these folders too |
