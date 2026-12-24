# Getting started

Install Agents Atlas and build the site of a repository.

## Install

| Requirement | Version |
|---|---|
| Python | 3.11 or newer |
| git | Optional: repository name, GitHub links, install commands and dates of last change |

```bash
python3 -m venv .venv && . .venv/bin/activate
pip install agents-atlas
agents-atlas --version
```

## Build a site

Point it at the root of the repository. It reads one of three starting points:

| Starting point | The root has | Command |
|---|---|---|
| Marketplace | `.claude-plugin/marketplace.json` | `agents-atlas build path/to/shop-plugins -o site` |
| Single plugin | `.claude-plugin/plugin.json` | `agents-atlas build path/to/orders -o site` |
| [Folders, no plugin](Folders-outside-plugins) | `.claude/`, or `skills/`, `agents/` or `commands/`, or folders named in `agents-atlas.yml` | `agents-atlas build path/to/shop-kit -o site` |

Open `site/index.html` in a browser. No server is needed. A marketplace prints, for example:

```text
agents-atlas: plugins/orders/commands/refund-order.md: a skill is also named refund-order
7 pages written to site
```

A file that cannot be used does not fail the build: it is listed on stderr, as in the first line. A
build never deletes a file it did not write, see [Output folder](Output).

## Next

| To | Read |
|---|---|
| Publish the site | [Publish on GitHub Pages](Publishing) |
| Include a plugin of another repository | [Plugins in other repositories](External-plugins) |
| Link the scripts your commands and skills run | [Configuration file](Configuration) |
| Change colours and fonts | [Styles](Styles) |
