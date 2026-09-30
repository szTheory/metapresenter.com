# MetaPresenter.com

[![Deploy to GitHub Pages](https://github.com/szTheory/metapresenter.com/actions/workflows/pages.yml/badge.svg)](https://github.com/szTheory/metapresenter.com/actions/workflows/pages.yml)

Static website for the [MetaPresenter Ruby gem](https://github.com/szTheory/meta_presenter), published at [sztheory.github.io/metapresenter.com](https://sztheory.github.io/metapresenter.com/).

## Publishing

GitHub Actions deploys the contents of `site/` to GitHub Pages whenever changes to that directory or the Pages workflow reach `master`. You can also start a deployment from the Actions tab with **Run workflow**. The published files are plain HTML, CSS, and images; deployment needs no Ruby, Node, or CMS credentials.

The page was restored from the Wayback Machine capture dated 2025-08-04. The original Middleman source is retained in `source/` for reference. That app reads copy from DatoCMS, and its credentials and content export are not in this repository, so the archived static page is the editable publishing source.

To edit the live page, update `site/index.html`, `site/assets/application.css`, or the assets in `site/images/`, then push to `master`.

## Original Middleman source

The legacy source app was built with Middleman and Webpack, deployed through Netlify, and used DatoCMS for content. Its old local development instructions and dependencies are preserved in the repository history; the current Pages workflow does not build that app.

## License

MIT. See [LICENSE](LICENSE).
