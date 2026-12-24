# Calls and mentions

A **mention** is the name of a skill or agent in the body of another. A **call** is work handed over.
Only calls draw solid lines and count in "Called by", access and the steps.

## A name counts as a mention when

| Written | Counts |
|---|---|
| `` `refund-checker` `` or `` `/refund-checker` `` | Yes |
| `orders:refund-checker`, `/refund-checker` | Yes |
| refund-checker in prose | Yes: it has a hyphen |
| courier in prose | No: a single word needs "skill" or "agent" after it |
| Inside another word or a path, such as `refund-checker.md` | No |
| An item of another plugin without `plugin:` | No |

## A mention is a call when

The description of the **target** names its caller: "Called by the refund-order skill", "used by
refund-order and track-order", or, for an agent, "for the refund-order skill".

Or the target is an **agent** and a sentence outside code blocks hands work to it:

| Sentence | Result |
|---|---|
| Launch the `refund-checker` agent. | Call |
| Call refund-checker. | Call |
| Delegate to the `refund-checker`. | Call |
| Hand off to `refund-checker`. | Call |
| Check it with the `refund-checker` agent. | Call |
| Use the refund-checker agent. | Call |
| Spawn `courier` and `refund-checker`. | Call of both |
| Run the courier agent. | Call |
| If the order is not paid, call `refund-checker`. | Call |
| Ask `refund-checker`. | Mention: "ask" hands nothing over |
| Never call `refund-checker`. | Mention: negated |
| The user can run `refund-checker`. | Mention: the user does it |
| The track-order skill calls `refund-checker`. | Mention: another skill does it |
| Say "run refund-checker" to start. | Mention: quoted text |

The hand-over words are call, run, spawn, launch, start, invoke, dispatch, delegate to and hand (off)
to. A verb in the body never makes a **skill** the target of a call: skills name each other to route and
compare.

Giving the **agent** as a `subagent_type` is a call too, anywhere in the body, code blocks included:

| Written | Result |
|---|---|
| `subagent_type: "orders:refund-checker"` | Call |
| `subagent_type="refund-checker"` or `"subagent_type": "refund-checker"` | Call |
| A table row with `subagent_type` and `refund-checker` | Call |
| Never use `subagent_type: refund-checker`. | No call: negated. In a code block it still counts |
| `subagent_type: general-purpose`, or an unknown name | Nothing |

The name is bare in its own plugin and `plugin:name` from another, in the same letter case.

## Not recognised

Passive voice, a negation after the name, a heading such as `## Never` over a list, single-quoted text
and subjects other than the user or a skill. When a line is read wrong, reword it, or declare the caller
in the description of the target.
