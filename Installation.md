## Using the template

You can easily create a new repository from this template. 

- Go to the repository [homepage](https://github.com/biodiversitydata/quarto-template).
- Click on **Use this template** (top right green button)
- Select **Create a new repository**.

A new page will appear:

<br/>

![Create repo from template](https://raw.githubusercontent.com/biodiversitydata/quarto-template/main/images/wiki/repo-from-template.png)

Then:
- Check the **Include all branches** box
- Select the **Owner** (personal account or organization)
- Choose a **Repository name**
- Make your repository **Public**
- Click on **Create repository**

<br/>

:tada: Your new repository is now created and contains the exact same directory structure, branches, and files as in the `quarto-template` repository. You can now work as usual and [**clone**](https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository) your new repository.

<br/>

## Setting up GH Pages

To make the slides [available online](https://rdatatoolbox.github.io/quarto-template) (i.e. deploy website), the [**GitHub Pages**](https://docs.github.com/en/pages/getting-started-with-github-pages/about-github-pages) option must be activated. Go the **Settings** of your new repository and click on the section **Pages**.

![Set up GitHub Pages](https://raw.githubusercontent.com/rdatatoolbox/quarto-template/main/images/wiki/deploy-slides.png)

By using this template, this configuration should be already set. Check that you have to good settings:

- **Deploy from a branch** selected
- **gh-pages** branch selected
- **/ (root)** folder selected

<br/>

After a few minutes, your presentation will be available at: `https://__ghaccount__.github.io/__reponame__`, where `__ghaccount__` is your GitHub account (or GitHub organization) and `__reponame__` your repository name.