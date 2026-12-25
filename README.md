# amgueye.dev

[![Build and Deploy](https://github.com/mariposamg/mariposamg.github.io/actions/workflows/pages-deploy.yml/badge.svg)](https://github.com/mariposamg/mariposamg.github.io/actions/workflows/pages-deploy.yml)

Source of [amgueye.dev](https://amgueye.dev), the blog of **Aminata Mariétou GUEYE**, Data & AI Architect.

Production lessons on Microsoft Fabric, Microsoft Foundry, Copilot Studio, RAG evaluation and agentic AI. Articles are in English, and several are also available in French.

## Run it locally

You need Ruby (the deployment uses 3.3) and Bundler.

```shell
bundle install
bash tools/run.sh    # serve at http://127.0.0.1:4000 with live reload
bash tools/test.sh   # production build, then HTML and internal link checks
```

A dev container is also available in `.devcontainer/`.

## Repository layout

| Path | Content |
| --- | --- |
| `_posts/` | Articles |
| `_tabs/` | About, Talks & Contributions, archives, categories and tags |
| `_data/`, `_includes/`, `_plugins/` | Labels, contact and share links, language switch, last-modified dates |
| `assets/img/posts/` | Covers and diagrams used in the articles |
| `assets/img/posts/src/` | SVG sources of some diagrams, and [icon credits](assets/img/posts/src/ICONS.md) |
| `personal-site/` | Redirect to [amgueye.dev/kahone](https://amgueye.dev/kahone/) |
| `tools/` | Local run and test scripts |

## Write an article

Create `_posts/YYYY-MM-DD-slug.md`. The article is published at `/posts/slug/`.

```yaml
---
title: "Article title"
date: 2026-12-25 08:00:00 +0100
categories: [Data Platform, AI]
tags: [microsoft-fabric, governance]
description: "One or two sentences for search results and social previews."
image:
  path: /assets/img/posts/cover.png
  alt: "What the cover shows"
---
```

Jekyll skips an article whose date is still in the future when the site is built.

### English and French

Recent articles hold both languages on one page. Add `title_fr`, `description_fr` and `image_fr` (`path` and `alt`) to the front matter, then:

```liquid
{% include post-lang-switch.html %}

<div class="post-lang" lang="en" markdown="1">
English version
</div>

<div class="post-lang" lang="fr" markdown="1">
Version française
</div>
```

English is the default. Add `?lang=fr` to the URL to link to the French version.

Some earlier articles use a separate file for each language, with `lang: fr-FR` in the French one.

## Deployment

A push to `main` builds the site, checks it with html-proofer and deploys it to GitHub Pages. If a check fails, nothing is deployed. Changes limited to `README.md`, `LICENSE` or `.gitignore` do not trigger a deployment.

## License

Articles and images: © Aminata Mariétou GUEYE, all rights reserved. Microsoft icons remain subject to [Microsoft's terms](assets/img/posts/src/ICONS.md).

The site is built with [Jekyll](https://jekyllrb.com) and the [Chirpy](https://github.com/cotes2020/jekyll-theme-chirpy) theme, from the [Chirpy Starter](https://github.com/cotes2020/chirpy-starter) template, under the [MIT license](LICENSE).
