# lauerja.github.io

Personal academic website for James Lauer, built with Jekyll and hosted on GitHub Pages.
No theme: the layout is in `_layouts/` and all styling is in `assets/css/style.css`.

## Where to edit things

| To change… | Edit |
| --- | --- |
| Bio (home page) | `_pages/about.md` |
| Research projects and home-page cards | `_data/research.yml` (set `featured: true` to show a project on the home page) |
| Methods & Skills | `_pages/research.html` |
| Publications, presentations, datasets | `_data/publications.yml` |
| Teaching and mentoring | `_pages/teaching.md` |
| Menu | `_data/navigation.yml` |
| Footer links, email, CV path | `_config.yml` |
| Colors and fonts | `:root` at the top of `assets/css/style.css` |
| CV | replace `assets/JamesLauerCV.pdf` |

Research photos go in `assets/images/research/` at 1200 × 800 px.

## Preview locally

```sh
bundle install
bundle exec jekyll serve
```

Then open http://localhost:4000. Restart the server after editing `_config.yml`.
