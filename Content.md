Files present in this repository can be grouped in two categories:
- files required by [**Quarto**](#quarto-files) to generate the presentation,
- files used to describe the [**GitHub repository**](#repository-files).

## Quarto files

- :page_facing_up: [`index.qmd`](https://github.com/rdatatoolbox/quarto-template/blob/main/index.qmd): the content of the Quarto presentation (including configuration options).
- :file_folder: [`sections`](https://github.com/rdatatoolbox/quarto-template/tree/main/sections): (optional) a folder used to store sections (`.qmd` files) of the Quarto presentation. These `.qmd` files must be linked in the [`index.qmd`](https://github.com/rdatatoolbox/quarto-template/blob/main/index.qmd). Using sections is optional and all content of the presentation can be written in [`index.qmd`](https://github.com/rdatatoolbox/quarto-template/blob/main/index.qmd). Here, we split the presentation in 3 sections:
  - :page_facing_up: [`title-slide.qmd`](https://github.com/rdatatoolbox/quarto-template/tree/main/sections/title-slide.qmd): a `.qmd` file for the first slide (title slide).
  - :page_facing_up: [`table-of-contents.qmd`](https://github.com/rdatatoolbox/quarto-template/tree/main/sections/table-of-contents.qmd): a `.qmd` file for the table of contents that can be reused in the presentation (if required).
  - :page_facing_up: [`quarto-basics.qmd`](https://github.com/rdatatoolbox/quarto-template/tree/main/sections/quarto-basics.qmd): a `.qmd` file the main content of the presentation.
- :file_folder: [`images`](https://github.com/rdatatoolbox/quarto-template/tree/main/images): a folder used to store images for Quarto presentation. It contains also two subfolders:
  - :file_folder: [`readme`](https://github.com/rdatatoolbox/quarto-template/tree/main/images/readme): images used in the [`README.md`](https://github.com/rdatatoolbox/quarto-template/tree/main/README.md).
  - :file_folder: [`wiki`](https://github.com/rdatatoolbox/quarto-template/tree/main/images/wiki): images used in the [Wiki](https://github.com/rdatatoolbox/quarto-template/wiki).
- :file_folder: [`styles`](https://github.com/rdatatoolbox/quarto-template/tree/main/styles): a folder used to store `.css` and `.scss` files defining the theme of the presentation ([`main.scss`](https://github.com/rdatatoolbox/quarto-template/blob/main/styles/main.scss)). These `.css` and `.scss` are linked in the [`index.qmd`](https://github.com/rdatatoolbox/quarto-template/blob/acd0c57dbce24f2b18ff4f710a3872e925877dca/index.qmd#L11) (section `theme` of the YAML header).
- :file_folder: [`_extensions`](https://github.com/rdatatoolbox/quarto-template/tree/main/_extensions): a folder used to store Quarto extensions used in the presentation. It contains two extensions: 
  - :file_folder: [`quarto-ext/fontawesome`](https://github.com/rdatatoolbox/quarto-template/tree/main/_extensions/quarto-ext/fontawesome): a Quarto extension used to insert [Font Awesome](https://fontawesome.com/search) icons.
  - :file_folder: [`schochastics/academicons`](https://github.com/rdatatoolbox/quarto-template/tree/main/_extensions/schochastics/academicons): a Quarto extension used to insert [Academicons](https://jpswalsh.github.io/academicons/) icons.


## Repository files

- :page_facing_up: [`README.md`](https://github.com/rdatatoolbox/quarto-template/tree/main/README.md): a `markdown` file describing the repository.
- :page_facing_up: [`LICENSE.md`](https://github.com/rdatatoolbox/quarto-template/tree/main/LICENSE.md): a `markdown` file with the license content (default is [CC BY 4.0](https://choosealicense.com/licenses/cc-by-4.0/)).
- :page_facing_up: [`CODE_OF_CONDUCT.md`](https://github.com/rdatatoolbox/quarto-template/blob/main/CODE_OF_CONDUCT.md): a `markdown` file describing the code of conduct for contributors.
- :page_facing_up: [`CONTRIBUTING.md`](https://github.com/rdatatoolbox/quarto-template/blob/main/CONTRIBUTING.md): a `markdown` file describing how contributors can help and be involved in this project.
- :page_facing_up: [`_quarto.yml`](https://github.com/rdatatoolbox/quarto-template/blob/main/_quarto.yml): the Quarto configuration file (required by the GitHub Action to render the presentation).
- :file_folder: [`.github`](https://github.com/rdatatoolbox/quarto-template/tree/main/.github): a folder used to store files specific to GitHub. It contains two subfolders: (e.g. automatically render the `.qmd` files after a `git push`).
  - :file_folder: [`ISSUE_TEMPLATE`](https://github.com/rdatatoolbox/quarto-template/tree/main/.github/ISSUE_TEMPLATE): a folder containing [Issue templates](https://docs.github.com/en/communities/using-templates-to-encourage-useful-issues-and-pull-requests/configuring-issue-templates-for-your-repository) written in `markdown`.
  - :file_folder: [`workflows`](https://github.com/rdatatoolbox/quarto-template/tree/main/.github/workflows): a folder containing configuration files (`yaml` files) to define [GitHub Actions](https://github.com/features/actions). It contains only one GitHub action:
    - :page_facing_up: [`quarto-render.yml`](https://github.com/rdatatoolbox/quarto-template/blob/main/.github/workflows/quarto-render.yml): an action that will automatically convert the `index.qmd` into an `index.html` and push presentation files on the [`gh-pages`](https://github.com/rdatatoolbox/quarto-template/tree/gh-pages) branch. This action is triggered after a push on the `main` branch.