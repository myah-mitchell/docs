# docs

Source for [Docs](https://docs.myah-mitchell.com/), a general wiki of how-tos, built with [MkDocs](https://www.mkdocs.org/) and [Material for MkDocs](https://squidfunk.github.io/mkdocs-material/). Pages live in `content/`, text that several pages include lives in `snippets/`, and the navigation is in `mkdocs.yml`.

Anything about the self-hosted fleet belongs in [fleet-docs](https://github.com/myah-mitchell/fleet-docs). Pages here link to it and do not repeat it.

Every page follows the [Markdown style guide](https://fleet-docs.myah-mitchell.com/standards/markdown-style-guide/) kept in fleet-docs. See [Standards](content/standards/index.md) for the one rule that differs here.

## Preview locally

```bash
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/mkdocs serve
```

Open `http://127.0.0.1:8000/`. The page reloads on save.

Before pushing, run the same checks CI does:

```bash
.venv/bin/mkdocs build --strict
npx markdownlint-cli2 "**/*.md" "#.venv" "#site"
```

`--strict` fails on any broken link or anchor.

## Publishing

Every push to `main` builds the site and deploys it to GitHub Pages through `.github/workflows/pages.yml`. The repo's *Settings > Pages > Source* must be set to **GitHub Actions**.

## Adding a page

1. Create the page in its topic's folder under `content/`, with a kebab-case filename.
2. Add it to `nav` in `mkdocs.yml`. Pages missing from `nav` still build, but nobody can find them.
3. Put images in an `img/` folder beside the page that uses them.

Each topic has its own folder under `content/`, such as `content/docker/`. The topic's introduction is `index.md`, and each how-to is a file beside it. A new topic also gets a row in the table in `content/index.md`. See [Standards](content/standards/index.md#where-a-page-lives) for which topic a page belongs to and the shape of a how-to.

A diagram is a `mermaid` code block in the page.

## Versions

`requirements.txt` pins MkDocs to 1.6. MkDocs 2.0 drops the plugin and theme system this site depends on, so do not upgrade past 1.x without planning a migration.

## License

Copyright (C) 2026 Myah Mitchell. Everything in this repo, the published pages and their code snippets included, is licensed under [Creative Commons Attribution-ShareAlike 4.0 International](LICENSE). You can copy, adapt, and republish it, commercially too, as long as you credit Myah Mitchell with a link to <https://docs.myah-mitchell.com/>, say what you changed, and release your version under the same license.
