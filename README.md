# Ayda Durubal — personal website

Source of the site at <https://ayda-durubal.github.io/Ayda-Durubal-portfolio/>. It is built with [Jekyll](https://jekyllrb.com/) and the [al-folio](https://github.com/alshedivat/al-folio) theme (MIT license, see [LICENSE](LICENSE)). Every push to `main` is built and published by `.github/workflows/deploy.yml`.

## How to update the content

You can edit every file below directly on GitHub (pencil icon), commit, and the site updates in a couple of minutes. No software to install.

| What you want to change | File |
| --- | --- |
| Name, site description, keywords | `_config.yml` |
| Home page text and subtitle | `_pages/about.md` |
| Profile photo | add `prof_pic.jpg` to `assets/img/` and uncomment the `profile:` block in `_pages/about.md` |
| CV (education, experience, awards, languages) | `_data/cv.yml` |
| CV download button | add the PDF to `assets/pdf/` and uncomment `cv_pdf` in `_pages/cv.md` |
| **Publications** | `_bibliography/papers.bib`: paste one BibTeX entry per paper (see the example inside the file) |
| **Projects** | one file per project in `_projects/` (copy an existing one). `category` must be `research` or `outreach`, or add a new category to `display_categories` in `_pages/projects.md`. Add `img: assets/img/your-image.jpg` for a card picture. Links to GitHub, papers or posters go in the body of the file |
| Social links (GitHub, LinkedIn, ORCID, email) | `_data/socials.yml` |
| News on the home page | files in `_news/`, then set `announcements.enabled: true` in `_pages/about.md` |

Things that are intentionally off for now: blog, news, comments and analytics. They can be turned on later.

## Publishing settings

- The site is published from the `gh-pages` branch (Settings → Pages → Deploy from a branch → `gh-pages`, folder `/`). That branch is created by the first run of the deploy workflow.
- `url` and `baseurl` in `_config.yml` match this repository name. If the repository is renamed to `ayda-durubal.github.io`, set `baseurl` to empty.

## Running locally (optional)

```bash
bundle install
LANG=C.UTF-8 bundle exec jekyll serve
```

Then open <http://localhost:4000/Ayda-Durubal-portfolio/>. A Docker setup is also included (`docker compose up`).
