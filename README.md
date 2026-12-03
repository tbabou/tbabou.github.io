# tbabou.github.io

Source for Talla F. Babou's personal website, served by GitHub Pages at <https://tbabou.github.io>.

## Where the content lives

| Page | File |
| --- | --- |
| About (home) | `_pages/about.md` |
| Research | `_pages/research.md` |
| Publications | `_pages/publications.md` |
| CV | `_pages/cv.md` |
| Top menu | `_data/navigation.yml` |
| Sidebar, site title, description | `_config.yml` |

The sidebar photo is `images/headshot.jpg`, a square image that the theme displays as a circle. Downloadable files, such as a CV PDF, go in `files/` and are served at `https://tbabou.github.io/files/<name>`.

## Run locally

```
bundle install
bundle exec jekyll serve
```

The site is then at `http://localhost:4000`. Jekyll does not reload `_config.yml` while it runs; restart the server after a change to that file.

## Credits

The site uses the [academicpages](https://github.com/academicpages/academicpages.github.io) template by Stuart Geiger, a fork of the [Minimal Mistakes Jekyll Theme](https://mmistakes.github.io/minimal-mistakes/), which is © 2016 Michael Rose and released under the MIT License. See `LICENSE`.
