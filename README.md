# Personal site

The Hugo site behind my portfolio: an about page, an experience timeline, project write-ups and a few posts.

## Run it locally

You need the Hugo extended binary. The Netlify build pins Hugo 0.123.7 (`netlify.toml`) and the theme requires at least 0.120.0.

```bash
hugo server -D      # drafts included, serves http://localhost:1313
hugo --gc --minify  # one-off build into public/
```

## Layout

| Path | What is in it |
|------|---------------|
| `content/` | Pages and posts: `about/`, `experience/`, `portfolio/`, `posts/` |
| `themes/nomad-tech/` | The theme, vendored into the repo (Nomad Tech, MIT) |
| `static/` | Files served as-is: images, `resume.pdf`, papers |
| `public/` | Generated build output. Committed, but never edited by hand: it is overwritten on every build |
| `hugo.toml` | Site config: title, menu, taxonomies, pagination |

## Deploy

Netlify builds on push. The command and publish directory live in `netlify.toml`, which also pins Hugo, Go, Dart Sass and Node versions so a local build matches the deployed one.

New content goes in `content/` with front matter matching the existing pages (the theme reads `title`, `date`, `description`, `categories` and `tags`).
