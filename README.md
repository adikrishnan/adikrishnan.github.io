# adikrishnan.dev

Personal blog of Adi Krishnan, built with [Hugo](https://gohugo.io) and the [PaperMod](https://github.com/adityatelange/hugo-PaperMod) theme, deployed to [GitHub Pages](https://pages.github.com) at **https://adikrishnan.dev**.

## Layout

```
.
├── .github/workflows/hugo.yml   # build + deploy pipeline
├── content/                     # Markdown posts and pages
│   ├── about.md
│   ├── search.md
│   └── posts/
├── static/CNAME                 # custom domain for GitHub Pages
├── themes/PaperMod/             # git submodule
└── hugo.toml                    # site config
```

## Local development

Requires [Hugo Extended](https://github.com/gohugoio/hugo/releases) (`hugo version` should say `+extended`).

```bash
git clone --recurse-submodules https://github.com/adikrishnan/adikrishnan.github.io.git
cd adikrishnan.github.io
hugo server -D   # http://localhost:1313
```

If you forgot `--recurse-submodules`:

```bash
git submodule update --init --recursive
```

## Writing a post

```bash
hugo new content/posts/my-post.md
```

Edit the front matter and Markdown, then commit and push — GitHub Actions builds and deploys automatically.

## Deploy

Pushing to `main` triggers `.github/workflows/hugo.yml`, which builds the site with Hugo Extended and publishes it to GitHub Pages. No manual build step required.

## Custom domain

`adikrishnan.dev` is configured via `static/CNAME` and the repository's Pages settings. DNS records required:

| Type  | Host | Value                       |
|-------|------|-----------------------------|
| A     | `@`  | `185.199.108.153`           |
| A     | `@`  | `185.199.109.153`           |
| A     | `@`  | `185.199.110.153`           |
| A     | `@`  | `185.199.111.153`           |
| CNAME | `www`| `adikrishnan.github.io`     |

## License

Content in `content/` is © Adi Krishnan. Theme and tooling retain their upstream licenses (MIT).
