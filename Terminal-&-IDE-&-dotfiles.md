# Articles
- [How to write great git commit messages|](https://bitspeicher.blog/how-to-be-a-good-commitizen/)
- [How to Lint Commit Messages with Husky and CommitLint](https://betterprogramming.pub/how-to-lint-commit-messages-with-husky-and-commitlint-b51d20a5e514) ⭐⭐
- [How to customize Conventional Commits in a .NET application using GitHooks](https://www.code4it.dev/blog/conventional-commit-with-githooks) ⭐⭐
- [Placing hooks configuration in .huskyrc, .huskyrc.json or .huskyrc.js file not working](https://github.com/typicode/husky/issues/413)
- [Use EditorConfig - Rider](https://www.jetbrains.com/help/rider/2022.3/Using_EditorConfig.html) ⭐
- [Configure code inspection settings](https://www.jetbrains.com/help/rider/Code_Analysis__Configuring_Warnings.html) ⭐
- [Code Inspections in C# - Rider](https://jetbrains.com.xy2401.com/help/resharper/Reference__Code_Inspections_CSHARP.html) ⭐
- [Index of EditorConfig properties - Rider](https://jetbrains.com.xy2401.com/help/resharper/EditorConfig_Index.html) ⭐
- [How did I automate the setup of my developer Windows laptop?](https://www.techwatching.dev/posts/automate-developer-machine)
- [Automating my development machine installation](https://laurentkempe.com/2018/06/01/Automating-development-machine-installation/)
- [Automate Windows 10 Developer Machine Setup](https://edi.wang/post/2018/12/21/automate-windows-10-developer-machine-setup)
- [Development environment based on Windows Terminal + WSL + ZSH + dotfiles](https://nikiforovall.github.io/productivity/2019/11/30/nikiforovall-setup.html)

# Tools & Plugins
- [carloscuesta/gitmoji](https://github.com/carloscuesta/gitmoji) - An emoji guide for your commit messages. 😜
- [patou/gitmoji-intellij-plugin](https://github.com/patou/gitmoji-intellij-plugin) - Intellij plugin for adding a button on the commit dialog to add gitmoji
- [belav/csharpier](https://github.com/belav/csharpier) - CSharpier is an opinionated code formatter for c#.
- [https://plugins.jetbrains.com/plugin/18243-csharpier](https://plugins.jetbrains.com/plugin/18243-csharpier)
- [carloscuesta/gitmoji-cli](https://github.com/carloscuesta/gitmoji-cli) - A gitmoji interactive command line tool for using emojis on commits. 💻
- [folke/devmoji](https://github.com/folke/devmoji) - 🤖 🚀 ✨ Emojify your conventional commits with Devmoji
- [vivaxy/vscode-conventional-commits](https://github.com/vivaxy/vscode-conventional-commits) - 💬Conventional Commits for VSCode. ⭐⭐
- [lppedd/idea-conventional-commit](https://github.com/lppedd/idea-conventional-commit) - Intellij Context and template-based completion for conventional/semantic commits.
- [commitizen/cz-conventional-changelog](https://github.com/commitizen/cz-conventional-changelog) - A commitizen adapter for the angular preset
- [commitizen/cz-cli](https://github.com/commitizen/cz-cli) - The commitizen command line utility. ⭐⭐
- [streamich/git-cz](https://github.com/streamich/git-cz) - Semantic Git commits ⭐⭐
- [conventional-changelog/commitlint](https://github.com/conventional-changelog/commitlint) - Lint commit messages ⭐⭐

# Notes
- for setup [cz-cli](https://github.com/commitizen/cz-cli) with other plugins we shoud add a `.czrc` file in root folder `user-name` with path of plugin:
``` json
{
  "path": "git-cz"
}
```

``` json
{
  "path": "cz-conventional-changelog"
}
```