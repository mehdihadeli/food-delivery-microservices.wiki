# Articles
- [How to write great git commit messages|](https://bitspeicher.blog/how-to-be-a-good-commitizen/)
- [How to Lint Commit Messages with Husky and CommitLint](https://betterprogramming.pub/how-to-lint-commit-messages-with-husky-and-commitlint-b51d20a5e514) ⭐⭐
- [Placing hooks configuration in .huskyrc, .huskyrc.json or .huskyrc.js file not working](https://github.com/typicode/husky/issues/413)
- [How to customize Conventional Commits in a .NET application using GitHooks](https://www.code4it.dev/blog/conventional-commit-with-githooks) ⭐⭐
- [https://www.conventionalcommits.org](https://www.conventionalcommits.org/en/)
- [Conventional Commit Messages](https://gist.github.com/qoomon/5dfcdf8eec66a051ecd85625518cfd13) ⭐
- [Conventional Commits: A Better Way](https://medium.com/neudesic-innovation/conventional-commits-a-better-way-78d6785c2e08) ⭐⭐
- [Conventional Commits - Human and machine-readable commit messages](https://hemdan.hashnode.dev/conventional-commits) ⭐⭐
- [How to customize Conventional Commits in a .NET application using GitHooks](https://www.code4it.dev/blog/conventional-commit-with-githooks) ⭐⭐


# Tools & Plugins

- [vivaxy/vscode-conventional-commits](https://github.com/vivaxy/vscode-conventional-commits) - 💬Conventional Commits for VSCode. ⭐⭐
- [lppedd/idea-conventional-commit](https://github.com/lppedd/idea-conventional-commit) - Intellij Context and template-based completion for conventional/semantic commits.
- [commitizen/cz-conventional-changelog](https://github.com/commitizen/cz-conventional-changelog) - A commitizen adapter for the angular preset
- [commitizen/cz-cli](https://github.com/commitizen/cz-cli) - The commitizen command line utility. ⭐⭐
- [streamich/git-cz](https://github.com/streamich/git-cz) - Semantic Git commits ⭐⭐
- [conventional-changelog/commitlint](https://github.com/conventional-changelog/commitlint) - Lint commit messages ⭐⭐
- [aslafy-z/conventional-pr-title-action](https://github.com/aslafy-z/conventional-pr-title-action)
- [bcoe/conventional-release-labels](https://github.com/bcoe/conventional-release-labels) ⭐
- [compilerla/conventional-pre-commit](https://github.com/compilerla/conventional-pre-commit) ⭐
- [conventional-changelog/commitlint](https://github.com/conventional-changelog/commitlint) ⭐⭐
- [webiny/action-conventional-commits](https://github.com/webiny/action-conventional-commits) ⭐⭐
- [conventional-changelog/conventional-changelog](https://github.com/conventional-changelog/conventional-changelog) ⭐⭐

# Notes
- for setup [cz-cli](https://github.com/commitizen/cz-cli) with [git-cz](https://github.com/streamich/git-cz#install-globally-with-commitizen) plugins, we should add a `.czrc` file in root folder, `%userprofile%` windows or `~` Ubuntu, with path of plugin:

``` bash
echo '{ "path": "git-cz" }' > ~/.czrc
```

``` json
{
  "path": "git-cz"
}
```