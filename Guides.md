# Guides

Pages written by hand, such as the wiki of your repository, become part of the site: a **Guides** tab, a
block on Home and results in the search. Without `guides`, the site has none of this.

## Configuration

```yaml title="agents-atlas.yml"
guides:
  path: wiki
  home: 4
```

`path` is a folder of Markdown, relative to the configuration file. `home` is how many guides Home shows:
`true` for all, `false` for none, or a number for the first ones (default `4`). The keys are in
[Configuration file](Configuration#guides).

`build --guides PATH` reads another folder instead, such as a wiki cloned elsewhere. It wins over `path`;
`home` still applies.

The `agents-atlas.yml` of the repository can only name a folder inside it, with no symbolic link. A
file given with `--config` and the `--guides` option can name any folder.

## Which pages are guides

`_Sidebar.md` gives the guides, their names, order and sections:

```markdown title="_Sidebar.md"
**Get started**

- [Install and updates](Install-and-updates)
- [[Named paths|Named-paths]]

## Repository

- [[Maintenance]]
```

| In the sidebar | On the site |
|---|---|
| A bold or heading line with no link | A section. One with no guide is left out |
| A link to a page of the folder | A guide, named as the link |
| Links above the first section | Guides with no section title |
| An external link | Skipped |
| A link to a page that is not there | Skipped, with a warning |
| A second link to a page | Skipped: the page keeps its first name and section |
| A reference link, `[x][ref]` | Not read |

A page that the sidebar does not list is not published, and the build says so. Without `_Sidebar.md`,
every `.md` of the folder is a guide, in alphabetical order. A file that starts with `_` never is one, and
folders inside the folder are not read.

## What a page becomes

| In the page | On the site |
|---|---|
| The level 1 heading that opens it | Left out: the title is the name in the sidebar. A link to it goes to the top of the page |
| The introduction: the first paragraph before any other heading | The description on the cards and in the search. No introduction, no description |
| HTML comments and YAML front matter | Left out |
| A link to another guide, `[x](Page)`, `[x](Page.md#section)` or `[[Page]]` | That guide, at that heading |
| A link to a page that is not a guide, named like one plugin, folder, command, skill or agent | Its page |
| A link to a file of the repository, when the folder is part of it | The page of the item, or the file on GitHub |
| Any other relative link | Plain text |
| A relative image inside the folder | Copied: PNG, JPEG, GIF, WebP or AVIF, up to 10 MB |
| An image on the web | A link: the site loads nothing from the network |
| An SVG image, an image outside the folder, other HTML | Text. An SVG can run scripts when opened by its address |

## Publish a wiki

A GitHub wiki is a repository of its own. Clone it in the workflow of
[Publish on GitHub Pages](Publishing) and pass the folder:

```yaml title=".github/workflows/docs.yml"
      - run: git clone --depth 1 "https://github.com/${{ github.repository }}.wiki.git" "$RUNNER_TEMP/wiki"
      - run: pip install agents-atlas
      - run: agents-atlas build . -o site --guides "$RUNNER_TEMP/wiki"
```

This is enough for the wiki of a public repository. A private one needs a token to be cloned, and its
text is then published on your site. A change to the wiki alone does not start this workflow: run it by
hand, or add `gollum:` to its `on:`.
