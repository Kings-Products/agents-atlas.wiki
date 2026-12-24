# Styles

The look is a set of CSS custom properties at the top of `assets/site.css`, with a dark variant under
`[data-theme="dark"]`.

```bash
agents-atlas build path/to/shop-plugins -o site --style theme.css
```

The file is copied to `assets/style.css` and loaded after `site.css`, so it only overrides what it
changes. `default` is the only built-in style.

```css title="theme.css"
:root { --skill: #8a3200; }
[data-theme="dark"] { --skill: #ffab91; }
```

A token set only in `:root` applies to both themes.

| Tokens | For |
|---|---|
| `--bg`, `--panel`, `--raised`, `--hover`, `--line`, `--strong` | Surfaces and borders |
| `--text`, `--soft`, `--muted`, `--accent` | Text and controls |
| `--command`, `--skill`, `--agent`, `--plugin`, `--script` | The colour of each kind; the Agents Atlas icon beside the site name uses those of skill, agent and plugin |
| `--font`, `--mono`, `--t-*`, `--w-*` | Type |

The name beside the icon is the name of your marketplace or plugin; `--site-name` changes it.
