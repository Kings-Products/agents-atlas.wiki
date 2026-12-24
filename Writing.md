# Writing commands, skills and agents

What to write in a command, skill or agent so that each part of its [page](Pages) is filled. Nothing is required.

```markdown title="skills/refund-order/SKILL.md"
---
name: refund-order
description: Refunds an order after checking the policy. Use when the user says "refund this order".
---

## 1. Check the order

Launch the `refund-checker` agent with the order number.

## Never

- Refund an order twice.
```

```markdown title="agents/refund-checker.md"
---
name: refund-checker
description: Checks whether an order can be refunded. Called by the refund-order skill.
model: haiku
tools: Read, Grep
---

## Input

- `order`: the order number.

## Output

One line: `yes` or `no`, then the reason.
```

| To show | Write | For |
|---|---|---|
| The name | `name` in the front matter; without it, the folder or file. An [agent in a folder](Folders-outside-plugins#what-is-read-of-a-folder) needs it, and a command is named by its path | Skills, agents |
| The summary | A first sentence of `description` that says what it does, without asides. A command with no `description` shows its first line of text | All |
| "Ask for it like this" | What a person says, in double quotes, in `description`. A phrase with `...` is left out | Commands, skills |
| Steps, and the agents each one calls | `## 1. Title` headings; `## 2b. Title` also works | Commands, skills |
| "What it never does" | A `##` heading with "Never", "Avoid", "Limits" or "Fixed rules", not numbered, over a list | All |
| "What it receives" | A `##` heading with "Input" or "Inputs" over a list, one ``- `name`: text`` per line | Agents |
| "What it returns" | A `##` heading with "Output", "Report", "Return" or "Returns" | Agents |
| The model | `model` in the front matter; without it, the model of the session | Agents |
| Tools and [access](Pages#pages) | `tools` in the front matter; without it, every tool | Agents |
| "Called by" | [A sentence that hands work over, a `subagent_type`, or the caller in the description](Calls) | All |
| What to write after the name, and the tools used without asking | `argument-hint` and `allowed-tools` in the front matter | Commands |
| The model of a command | `model` in the front matter | Commands |
| "Files" | Files in the folder of the skill | Skills |
| Links between pages | A name in backticks, or a relative link to the file | All |

Task list items (`- [ ]`) are drawn as boxes.
