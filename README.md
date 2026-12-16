# matteozavatteri.github.io

Personal academic website, built by GitHub Pages with Jekyll.

The site is a single page. Its sections, in order, are listed in `_data/sections.yml`.
Each one is a file in `_includes/sections/` (Markdown with HTML entries), and its title
is both the heading and its entry in the left menu. The layout is
`_layouts/onepage.html` and the style `assets/css/onepage.css`. The old page addresses
(`/publications/`, `/talks/`, …) redirect to their section (`_pages/redirects/`).

## Preview locally

With Podman (or Docker), from the repository's folder:

```
podman run --rm -p 4000:4000 -v "$PWD":/srv/site:Z -v site-gems:/usr/local/bundle \
  -w /srv/site docker.io/library/ruby:3.3 \
  bash -c "bundle install && bundle exec jekyll serve --host 0.0.0.0 --config _config.yml,_config.dev.yml"
```

then open http://127.0.0.1:4000/.

Built from the [Academic Pages](https://github.com/academicpages/academicpages.github.io)
template, a fork of the [Minimal Mistakes](https://mmistakes.github.io/minimal-mistakes/)
Jekyll theme (MIT License, see `LICENSE`).
