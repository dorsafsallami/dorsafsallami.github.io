# dorsafsallami.github.io

Personal academic website of Dorsaf Sallami, published at <https://dorsafsallami.github.io/>.

The site is built with [Hugo](https://gohugo.io/) (extended, v0.115.4) using the small set of
templates in `layouts/` and the stylesheet in `assets/css/main.css`; no external theme is used.

## Updating content

| What | Where |
| --- | --- |
| Homepage bio, role line, affiliations | `content/_index.md` |
| Full biography | `content/bio.md` |
| News | `data/news.yaml` (`short` on the homepage, full `text` on `/news/`) |
| Publications | `data/publications.yaml` |
| Talks | `data/talks.yaml` (Talks & Media page) |
| Media | `data/media.yaml` (Talks & Media page) |
| Teaching & Mentorship | `content/teaching/_index.md` |
| Service | `content/services/_index.md` |
| Navigation, contact links, email | `config.yml` |
| CV, portrait, slides, posters | `static/` (use lowercase file names) |

Each data file starts with a comment describing its fields. Keep lists newest-first.

## Previewing locally

Install Hugo extended (e.g. `winget install Hugo.Hugo.Extended` or `brew install hugo`), then:

```sh
hugo server
```

and open <http://localhost:1313/>. `hugo --gc --minify` builds the site into `public/` (ignored by git).

## Publishing

Pushing to the `main` branch triggers `.github/workflows/hugo.yml`, which builds the site and
deploys it to GitHub Pages (repository **Settings → Pages → Source: GitHub Actions**).
