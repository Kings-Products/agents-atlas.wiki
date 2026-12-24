# ![Agents Atlas](https://raw.githubusercontent.com/Kings-Products/agents-atlas/main/docs/logo.svg)

Agents Atlas is a Python command line tool that reads the Claude Code extensions of a repository and builds
a static reference site of them: plugins, slash commands, skills and agents, in a plugin or in
[folders outside plugins](Folders-outside-plugins).

An AI can read this documentation as text: [llms.txt](https://kings-products.github.io/agents-atlas/llms.txt)
lists the pages and [llms-full.txt](https://kings-products.github.io/agents-atlas/llms-full.txt) holds them all.

## What you get

| You get | Details |
|---|---|
| A page per plugin, folder, command, skill and agent | What it does, what to say to use it, what it touches, who uses it, see [Pages and Flow](Pages) |
| A drawing of who calls whom | Commands, skills, agents and scripts, with [calls told apart from mentions](Calls) |
| Search and filters | By name, description and quoted phrase, and by type and what an item can reach |
| The evals in words | [What each case checks](Evals) |
| A plain static site | HTML, CSS and scripts with relative links, no network requests, light and dark |

The repository is read, never run, and no model is called: see the [trust model](Features#trust-model).

## Next

| To | Read |
|---|---|
| Build your first site | [Getting started](Getting-started) |
| Put it online | [Publish on GitHub Pages](Publishing) |
| Know what ends up on the pages | [What is read](Features) |
| Make the pages read well | [Writing commands, skills and agents](Writing) |
