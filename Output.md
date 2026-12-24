# Output folder

The folders a build accepts, how it rebuilds one and the files it writes. A build never deletes or overwrites a file it did not write.

## Which folders are accepted

| Folder given to `-o` | Result |
|---|---|
| Missing or empty | Accepted |
| Holds an earlier build | Accepted and updated |
| Holds other files and no `.agents-atlas.json` | Refused |
| The repository folder, a copy given with `--plugin-path`, or one of their parents | Refused |
| Holds a file the build reads (command, skill, agent, eval, guide, configuration, style) | Refused |
| Inside the repository, holding none of those (such as `docs/site`) | Accepted |

A refusal exits with code 2 and changes nothing.

## Rebuilding

`.agents-atlas.json` lists every file the build wrote.

| Case | What happens |
|---|---|
| A listed file the new build no longer has | Removed, then the folders left empty |
| A file that is not listed, such as `CNAME` | Stays |
| A file that is not listed where a new page would go | The build stops and names it |
| A symbolic link where the site needs a file or folder | Reported, never written through |

The site is rendered in a temporary folder first, so a page that fails to render changes nothing.

## Files

| File | Path |
|---|---|
| Home, Flow, Icons | `index.html`, `flow.html`, `icons.html` |
| One per plugin, folder, command, skill and agent | `plugins/<name>.html`, `folders/<name>.html`, `commands/<name>.html`, `skills/<name>.html`, `agents/<name>.html`. See [File names](#file-names) |
| With guides | `guides/index.html`, `guides/<page>.html`, their images in `guides/files/`, `assets/guides.css` |
| Two commands, two skills or two agents with one name | `<folder>/<plugin or group>.<name>.html`, as in `skills/shop.refund.html` |
| Styles, scripts, fonts, licences, search data, icon | `assets/` |

An empty `.nojekyll` is written too.

## File names

| Name | File |
|---|---|
| Has a character other than letters, digits, `_`, `.` and `-` | It becomes `-`: `orders:track` is `commands/orders-track.html` |
| Starts or ends with `.` or `-` | They are dropped: `.claude` is `folders/claude.html` |
| Longer than 80 bytes | Cut |
| Reserved by a file system, such as `con` | `_` goes in front |
| Differs from another only in letter case | Counts as the same name |
| Still taken by another page | A number is added, as in `shop-2.html` |
