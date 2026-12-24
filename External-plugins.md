# Plugins in other repositories

A plugin of another repository is listed without commands, skills or agents until `--plugin-path` includes a
local copy of it. Its marketplace entry has an object as `source`, and nothing is downloaded.

```json title=".claude-plugin/marketplace.json"
{ "name": "reviews", "source": { "source": "github", "repo": "example/shop-reviews" } }
```

```bash
git clone https://github.com/example/shop-reviews ../shop-reviews
agents-atlas build . -o site --plugin-path reviews=../shop-reviews
```

| Rule | Detail |
|---|---|
| Name | The `name` of the marketplace entry. A name that is not an external plugin stops the run |
| Repeat | Once per plugin: `--plugin-path a=... --plugin-path b=...` |
| `git-subdir` source | The plugin is read from its `path` inside the copy |
| Links | Point at the repository of the source, or at the `origin` remote of the copy |
| Configuration | `commands` applies to the copy, `exclude` does not |
| Problems | Reported with the name of the plugin in front |

Both `build` and `inspect` take the option. To publish it, see
[Publish on GitHub Pages](Publishing#with-a-plugin-of-another-repository).
