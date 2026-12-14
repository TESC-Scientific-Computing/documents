# documents
Documentation for Scientific Computing

## Publishing

The Quarto website is rendered and deployed to GitHub Pages when changes are
pushed to `main`. Pull requests render the site without publishing it. The
workflow can also be started manually from the Actions tab.

In the repository's **Settings > Pages**, set the build and deployment source
to **GitHub Actions**. The project files must be committed to the repository
before the workflow can render them.

To preview the site locally, install [Quarto](https://quarto.org/docs/get-started/)
and run `quarto preview` from the repository root.
