# Pages and Flow

## Pages

| Page | Shows |
|---|---|
| Home | Totals, the command that adds the marketplace, and every plugin and [group of folders](Configuration#folders-outside-plugins) with its commands, skills and agents. With guides, a block of them above the search. Search, filters by type and access, list or cards |
| Guides | With [guides](Guides): every one as a card, under its section |
| Guide | The page, its index and the previous and next guide. The sidebar lists the guides instead of the plugins |
| Plugin | Install commands, Map of who calls whom, commands, skills, agents, permissions, evals that belong to no item |
| Folder | Map of who calls whom and the items. Called a skill folder when the groups hold only skills. No install command |
| Command | How to call it, what to write after the name, the tools it may use without asking, its model, and what a skill page shows |
| Skill | What to say to use it, Flow, steps, what it touches, scripts, limits, files, evals, who uses it, the file itself |
| Agent | Who calls it, what to check if you change it, what it receives and returns, tools, limits, evals, the file itself |
| Flow | The drawing of every plugin and group of folders |
| Icons | What each icon, colour and border means |

A section with nothing to show is left out. A count of zero is never shown, and a kind the site does not
have gets no legend, filter or Icons entry. The search of the sidebar (key `/`) covers plugins, groups of
folders, commands, skills, agents, scripts and guides. Pages open dark; the button of the sidebar
switches the theme and the browser remembers it.

A list of more than 20 commands, skills or agents starts with 10 rows and a "Show all" button, on the page of the
plugin and in the sidebar. On the page it also has a filter by name and description, which looks at every row.

"Access" is what an item reaches outside the machine of the session, from the `tools` of the agents:
`Browser`, `Email` or the name of another MCP server. A command or skill has the access of the agents it
calls. `Files`, `Terminal`, `Web` and `Other` are not access: they show in the tools of an agent and in
the permissions of its plugin, where an agent with no `tools` is listed as having every tool.

## Flow

| Element | Meaning |
|---|---|
| Columns | Scripts of other repositories, commands and skills (commands first), agents |
| Solid line with an arrow | A [call](Calls), or a script a command or skill runs |
| Dashed line | Only a [mention](Calls) |
| Click on a line | The lines of the files where it was written |
| Click on a name | Its page |

| Control | Does |
|---|---|
| Filter | Keeps what matches a name, a script or a file |
| Drawing / List | The same lines as a drawing or as a list |
| Show mentions | Shows or hides the dashed lines. The page opens with them when calls are fewer than one in five of its calls and mentions |
| Open all files | Lists the files of each command or skill in its node |
| Plugin or folder | Keeps one of them |

The filters stay in the address of the page, so it can be shared. Narrow windows show the list only. A
plugin with more than 60 nodes in a column or more than 250 lines is only listed, and the page says so.

| In the list | Meaning |
|---|---|
| "Called by 2", "Mentioned by 5" | It calls and mentions nothing itself |
| "12 with no links" | Commands, skills and agents of the plugin with no call, mention or script, from them or to them. Five names or fewer start open. The filter looks there too |

A plugin with no line at all has only its list. On its page, a list of more than 20 rows starts with 10 and a
"Show all" button. The Map of a plugin works the same way, counting what its own
commands, skills and agents call and mention.
