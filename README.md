# Ehghoreishi.github.io

Source for my personal academic website: **https://Ehghoreishi.github.io**

Ehsan Ghoreishi — Ph.D. student in Electrical and Computer Engineering at Virginia Tech,
working on deep reinforcement learning and resource allocation for URLLC/eMBB multiplexing
in 5G and O-RAN.

## Built with

Jekyll, served by GitHub Pages. The site is rebuilt and deployed automatically by the
workflow in `.github/workflows/deploy.yml` on every push to `master`.

## Layout

| Path             | Contents                                   |
| ---------------- | ------------------------------------------ |
| `_pages/`        | About, publications, CV, news, contact     |
| `_bibliography/` | BibTeX entries used on the publications page |
| `_news/`         | Short announcements shown on the home page |
| `_data/`         | CV and repository data                     |
| `assets/`        | Images, PDFs, stylesheets, scripts         |
| `_config.yml`    | Site-wide settings                         |

## Running locally

```bash
bundle install
bundle exec jekyll serve
```

Then open http://localhost:4000.

## License

Released under the MIT License — see [LICENSE](LICENSE). Site content (text, figures,
CV and publications) is © Ehsan Ghoreishi.
