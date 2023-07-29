## Services

### Pre requirements

- [git](https://git-scm.com/book/en/v2/Getting-Started-First-Time-Git-Setup). Cheatsheets - [from GitHub](https://education.github.com/git-cheat-sheet-education.pdf) - [from atlassian](https://www.atlassian.com/git/tutorials/atlassian-git-cheatsheet) - [from gitlab](https://about.gitlab.com/images/press/git-cheat-sheet.pdf) - [git flow](https://danielkummer.github.io/git-flow-cheatsheet/)
- [Docker](https://www.docker.com/get-started/). Cheatsheets - [from dockerlabs](https://dockerlabs.collabnix.com/docker/cheatsheet/) - [from docker](https://docs.docker.com/get-started/docker_cheatsheet.pdf).
- [docker-compose](https://docs.docker.com/compose/). Cheatsheets - [from devhints](https://devhints.io/docker-compose) - [from jonlabelle](https://gist.github.com/jonlabelle/bd667a97666ecda7bbc4f1cc9446d43a)

### Local setup

1. Clone the repository. See [Cloning a repository](https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository).
2. Follow the `.env` instructions of the repository.
3. Run `docker-compose up --build`.
4. Open the local URL specified in the repository.

### Workflow for new features/updates

1. Create a new branch. See [Create a new branch with git](https://github.com/Kunena/Kunena-Forum/wiki/Create-a-new-branch-with-git-and-manage-branches).
2. Code the feature/make updates.
3. Push the feature branch. See [Manage branches](https://github.com/Kunena/Kunena-Forum/wiki/Create-a-new-branch-with-git-and-manage-branches).
4. Create a merge request. See [Incorporating changes from a merge request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/incorporating-changes-from-a-pull-request/about-pull-request-merges).
5. Merge it. See [Incorporating changes from a merge request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/incorporating-changes-from-a-pull-request/about-pull-request-merges).
6. Create a release. See [Create a release](#creating-a-release)

### Creating a release

See [Creating a release](https://docs.github.com/en/repositories/releasing-projects-on-github/managing-releases-in-a-repository)

1. Go on the release page of the repository and click `Draft a new release`.
2. Click on `Choose a tag` and input the version you want following [Semantic Versioning](https://semver.org/lang/de/).
3. Click `Create new tag: *`.
4. Click on `Generate release notes`.
5. Make changes if needed.
6. Publish release.
7. Wait for action to finish.
8. Check the `production` environment if the deployment finished. See [about environments](https://docs.github.com/en/actions/deployment/targeting-different-environments/using-environments-for-deployment#about-environments).

### Create new services

1. make sure to install the [pre requirements](#pre-requirements).
1. Create a new public repository. See [Create a repo](https://docs.github.com/en/get-started/quickstart/create-a-repo).
2. Set it up following [repository-configuration](./repository-configuration.md).
3. Make your first commits.
4. Follow the setup form [reusable-workflows](https://github.com/Good-Games-Munich/reusable-workflows).

### Contributing

Contributions are what make the open source community such an amazing place to learn, inspire, and create. Any contributions you make are **greatly appreciated**.

1. Fork the Project
2. Create your Feature Branch (`git switch -c feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request
