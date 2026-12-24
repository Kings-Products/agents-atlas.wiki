# Publish on GitHub Pages

A workflow builds the site and publishes it on GitHub Pages at every push to `main`.

1. In the repository settings, under **Pages**, set the source to **GitHub Actions**.
2. Add this workflow.

```yaml title=".github/workflows/docs.yml"
name: Docs

on:
  push:
    branches: [main]
  workflow_dispatch:

permissions:
  contents: read

concurrency:
  group: pages

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
        with:
          fetch-depth: 0
          persist-credentials: false
      - uses: actions/setup-python@v7
        with:
          python-version: '3.13'
      - run: pip install agents-atlas
      - run: agents-atlas build . -o site
      - uses: actions/upload-pages-artifact@v5
        with:
          path: site

  deploy:
    needs: build
    runs-on: ubuntu-latest
    permissions:
      pages: write
      id-token: write
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    steps:
      - id: deployment
        uses: actions/deploy-pages@v5
```

| Line | Why |
|---|---|
| `fetch-depth: 0` | The date of last change of each item comes from the git history. A shallow clone leaves older dates out |
| `agents-atlas build .` | The repository name, for links and install commands, comes from the `origin` remote of the checkout |

Links are relative, so the site works under the `/<repository>/` path of GitHub Pages with no option.

## With a plugin of another repository

Check it out too and pass its folder, see [Plugins in other repositories](External-plugins). Replace
the `build` job:

```yaml title=".github/workflows/docs.yml"
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
        with:
          fetch-depth: 0
          persist-credentials: false
      - uses: actions/checkout@v7
        with:
          repository: example/shop-reviews
          path: external/reviews
          fetch-depth: 0
          persist-credentials: false
      - uses: actions/setup-python@v7
        with:
          python-version: '3.13'
      - run: pip install agents-atlas
      - run: agents-atlas build . -o site --plugin-path reviews=external/reviews
      - uses: actions/upload-pages-artifact@v5
        with:
          path: site
```

A private repository needs `token: ${{ secrets.<NAME> }}` on its checkout step, a token with read access to it. Its content is then
published on your site.
