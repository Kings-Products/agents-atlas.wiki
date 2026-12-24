# Getting started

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

Point it at the root of a marketplace (`.claude-plugin/marketplace.json`) or of a single plugin
(`.claude-plugin/plugin.json`).
A repository with neither, only a `.claude` folder or `skills/`, `agents/` and `commands/` at its root, works
too: see [Folders outside plugins](Configuration#folders-outside-plugins).

```bash
agents-atlas build path/to/shop-plugins -o site
```

Open `site/index.html` in a browser. No server is needed.

```text
agents-atlas: plugins/orders/commands/refund-order.md: a skill is also named refund-order
12 pages written to site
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
