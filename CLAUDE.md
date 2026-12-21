# docs

## Documentation

Markdown files follow the house standard at
<https://fleet-docs.myah-mitchell.com/standards/markdown-style-guide/>. In short: bold is what the reader does
(**Save**, **Deploy**), italic is what the screen says (*Username*,
*Settings > Variables*), code is a string the reader copies, types, runs
or matches exactly (`docker compose ps`, `--full`). A name being
described rather than reproduced stays plain. Never nest the markers,
never use bold or italic for stress or warnings, never hard-wrap prose,
and never use em-dashes.

This site is general, so examples use `example.com` and the
documentation address ranges (`192.0.2.0/24`, `2001:db8::/32`), not the
real domain the guide gives fleet repos. Real addresses, keys, and
tokens stay placeholders.

Anything about the self-hosted fleet belongs in fleet-docs. Link to
<https://fleet-docs.myah-mitchell.com/> and do not repeat it here.

## Checks

Run both before calling a change done:

```bash
.venv/bin/mkdocs build --strict
npx markdownlint-cli2 "**/*.md" "#.venv" "#site"
```

## Layout

Each topic has its own folder under `content/` (`linux/`, `docker/`),
with an `index.md` that introduces it and one file per how-to beside it.
There is no `how-to/` folder. A new page must be added to `nav` in
`mkdocs.yml`, and a new topic to the table in `content/index.md`.
