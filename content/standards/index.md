# Standards

Every page on this site follows the [Markdown style guide](https://fleet-docs.myah-mitchell.com/standards/markdown-style-guide/) kept in Fleet documentation. The guide is not copied here, so there is one version of it to keep right.

## The short version

Three markers, three meanings, no overlap.

| Marker | Meaning | Examples |
| --- | --- | --- |
| `**bold**` | Something the reader does or supplies | **Sign Up**, **Deploy**, **Save** |
| `*italic*` | Something printed on the screen being described | *Settings > Variables*, *Public key*, *Name* |
| `` `code` `` | A string the reader acts on: copies, types, runs, or matches exactly | `git status`, `/etc/hosts`, `--full` |

Bold never means "note this", so a reader can skim a page and see every action they have to take. Explanation always sits after the instruction it explains. Prose is not hard-wrapped. There are no em-dashes.

## What differs here

The guide tells fleet repos to use the real domain and the fleet's own addresses in examples. This site is general, so its examples use `example.com` and the documentation address ranges.

| Kind | Use |
| --- | --- |
| Domain | `example.com` and its sub-domains |
| IPv4 address | `192.0.2.0/24`, `198.51.100.0/24`, `203.0.113.0/24` |
| IPv6 address | `2001:db8::/32` |

The guide's fleet-only sections do not apply either: host and stack page templates, generated facts, and tool page templates.

## Linting

`.markdownlint.jsonc` at the root of the repo is the lint config from [the guide's linting section](https://fleet-docs.myah-mitchell.com/standards/markdown-style-guide/#linting). It catches the mechanical rules only. Emphasis and density are checked in review, so a green lint run is not a passing page. Use the guide's [review checklist](https://fleet-docs.myah-mitchell.com/standards/markdown-style-guide/#review-checklist) for that.
