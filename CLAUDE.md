# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Personal blog/site for afnan.io, built with Hugo and deployed by Netlify. There is no application code, test suite, or linter: the repo is Markdown content plus Hugo config.

## Commands

```sh
git submodule update --init --recursive   # theme is a git submodule; required before building
hugo server -D                            # local dev server with drafts (http://localhost:1313)
hugo --gc --minify                        # production build into public/ (what Netlify runs)
hugo new posts/<slug>.md                  # new post from archetypes/default.md (draft: true)
```

Netlify pins `HUGO_VERSION = "0.153.3"` in `netlify.toml`; use a matching (extended) Hugo locally to avoid build differences. Deploy previews build with `--buildFuture`, so future-dated posts show in previews but not production.

`deploy.sh` is a legacy script (references the old `black-and-light` theme and pushing `public/` to GitHub); deployment now happens via Netlify on push to `master`. `public/` and `resources/` are build output and are not committed.

## Structure

- `config.toml` — all site config. Theme is `hugo-theme-monochrome`; most features (math, Prism.js syntax highlighting with copy/line numbers, TOC, header anchors, site search via the home JSON output, image zoom) are toggled via `[params]` here rather than in templates.
- `themes/hugo-theme-monochrome/` — submodule pointing at the owner's fork (`github.com/afnanenayet/hugo-theme-monochrome`). The site has no project-level `layouts/`, so template changes belong in the fork (commit there, then bump the submodule pointer here).
- `content/posts/` — blog posts. Older posts use `YYYY-MM-DD-slug.md` filenames with Jekyll-era front matter (`layout`, `comments`, etc. — ignored by Hugo); newer ones are just `slug.md`. The `date` front matter field is what orders posts.
- `content/about.md`, `content/project.md` — standalone pages linked from the navbar menu defined in `config.toml`.
- `static/` — served verbatim (images under `static/images/`, PDFs/resume under `static/documents/`, `CNAME`).

## Content notes

- Math is rendered by MathJax (loaded by the theme when `enable_math` is on site-wide or `math: true` is set on a page): inline `$...$`, display `$$...$$`. The `katexVersion` and `highlightLanguages` params in `config.toml` are leftovers from an older theme and aren't used by the current one.
- Goldmark `unsafe = true` is set, so raw HTML in Markdown is rendered.
