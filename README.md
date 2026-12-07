# gorilla.github.io

Source of the Gorilla web toolkit website, <https://gorilla.github.io/>. It is a
[Hugo](https://gohugo.io/) site using the in-tree theme `themes/gorillawebtoolkit`.

## Layout

- `content/` - blog posts (`content/blog/`).
- `themes/gorillawebtoolkit/layouts/index.html` - the home page (package list and community links), written as HTML.
- `config.toml` - site configuration.

## Building locally

Install the extended edition of Hugo, at the version set by `HUGO_VERSION` in
`.github/workflows/hugo.yml` or newer, then run:

    hugo server            # live preview at http://localhost:1313/
    hugo --minify          # one-off build into ./public (git-ignored)

Add `--buildDrafts` to include posts with `draft: true`.

## Deploying

Pushing to `main` runs `.github/workflows/hugo.yml`, which builds the site with
Hugo and publishes it with GitHub Pages. The workflow can also be started by
hand from the Actions tab (`workflow_dispatch`). Actions are pinned by commit SHA;
when updating one, keep the version in the trailing comment in step.
