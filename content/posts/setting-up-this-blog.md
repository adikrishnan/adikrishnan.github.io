---
title: "Setting Up This Blog"
date: "2026-11-29"
draft: false
description: "How this Hugo + PaperMod + GitHub Pages blog was put together."
tags: ["hugo", "github-pages", "papermod"]
categories: ["notes"]
---

A short note on how this site is built, in case it's useful to anyone setting up something similar.

## Stack

- **Generator:** [Hugo Extended](https://gohugo.io) (static site generator, very fast)
- **Theme:** [PaperMod](https://github.com/adityatelange/hugo-PaperMod) (clean, minimal, dark/light, search)
- **Hosting:** [GitHub Pages](https://pages.github.com) on a custom apex domain
- **Deploy:** GitHub Actions builds the site and publishes via `actions/deploy-pages`

## Repo layout

```
.
├── .github/workflows/hugo.yml   # build + deploy pipeline
├── archetypes/
├── assets/
├── content/
│   ├── about.md
│   └── posts/
│       ├── hello-world.md
│       └── setting-up-this-blog.md
├── layouts/
├── static/
│   └── CNAME                    # custom domain for Pages
├── themes/PaperMod/             # git submodule
└── hugo.toml
```

## Why Hugo + GitHub Pages

- Free hosting on a custom domain with HTTPS
- Build pipeline runs in CI — no local build required to publish
- Markdown content is portable and long-lived
- Static output is fast and easy to cache

The full setup steps are in the repo's `README.md` if you want to copy the approach.
