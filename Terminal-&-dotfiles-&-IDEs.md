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
- [Dev Environment as a Code (DEaaC) with DevContainers, Dotfiles, and GitHub Codespaces](https://nikiforovall.github.io/productivity/devcontainers/2022/08/13/deaac.html)
- [Managing Your Dotfiles](https://www.anishathalye.com/2014/08/03/managing-your-dotfiles/) ⭐
- [Source-controlling Config files in Git (dotfiles?)](https://www.danclarke.com/config-files-in-git) ⭐⭐
- [CLI tools you won't be able to live without](https://dev.to/lissy93/cli-tools-you-cant-live-without-57f6) ⭐⭐
- [How to avoid git message "Merge remote-tracking branch xxx/xxxx into xxx" using IntelliJ IDEA?](https://youtrack.jetbrains.com/issue/IDEA-279984/How-to-avoid-git-message-Merge-remote-tracking-branch-xxx-xxxx-into-xxx-using-IntelliJ-IDEA)
- [Take your Windows PowerShell to the next level by Starship](https://dev.to/ganmahmud/take-your-windows-powershell-to-the-next-level-by-starship-2gb2)

# Videos
- [Windows Terminal, NeoVim, OhMyPosh!... Awesome combo!](https://www.youtube.com/watch?v=v34n_lgOe1c) ⭐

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

## Notes
- for setup [cz-cli](https://github.com/commitizen/cz-cli) with [git-cz](https://github.com/streamich/git-cz#install-globally-with-commitizen) plugins, we should add a `.czrc` file in root folder, `%userprofile%` windows or `~` Ubuntu, with path of plugin:

``` bash
echo '{ "path": "git-cz" }' > ~/.czrc
```

``` json
{
  "path": "git-cz"
}
```

# dotfiles
- [webpro/awesome-dotfiles](https://github.com/webpro/awesome-dotfiles)
- [TechWatching/dotfiles](https://github.com/TechWatching/dotfiles)
- [https://github.com/NikiforovAll/dotfiles](https://github.com/NikiforovAll/dotfiles)
- [Microsoft/windows-dev-box-setup-scripts](https://github.com/Microsoft/windows-dev-box-setup-scripts) - Scripts to simplify setting up a Windows developer box
- [chocolatey/boxstarter](https://github.com/chocolatey/boxstarter) - Repeatable, reboot resilient windows environment installations made easy using Chocolatey packages
- [laurentkempe/Cacao](https://github.com/laurentkempe/Cacao) - Leveraging Boxstarter and Chocolatey to quickly install most of the developers tools I use for my daily job!
- [jayharris/dotfiles-windows](https://github.com/jayharris/dotfiles-windows) - dotfiles for Windows, including Developer-minded system defaults. Built in PowerShell
- [Alex-D/dotfiles](https://github.com/Alex-D/dotfiles) - Windows + WSL 2 Ubuntu + Windows Terminal + zsh + systemd + p10k + Docker + IntelliJ IDEA + GitBash with zsh
- [JMOrbegoso/Dotfiles-for-Windows-11](https://github.com/JMOrbegoso/Dotfiles-for-Windows-11) - Dotfiles script to setup a development environment in Microsoft Windows 11.
- [renemarc/dotfiles](https://github.com/renemarc/dotfiles) - ~/. Cross-platform, cross-shell configuration files. ⚙️💻
- [bevry/dorothy](https://github.com/bevry/dorothy) - A better dotfile ecosystem with cross-platform automations. Supports fish, zsh, bash, mac, linux, windows. Zero to hero in minutes on new and existing machines.
- [kazhala/dotbare](https://github.com/kazhala/dotbare) - Manage dotfiles and any git directories interactively with fzf ⭐⭐
- [NikiforovAll/dotbot](https://github.com/NikiforovAll/dotbot)  ⭐⭐
- [anishathalye/dotfiles](https://github.com/anishathalye/dotfiles) - A tool that bootstraps your dotfiles  ⭐⭐
- [felipecrs/dotfiles](https://github.com/felipecrs/dotfiles) - Bootstrap your Ubuntu in a single command! ⭐⭐
- [nickjj/dotfiles](https://github.com/nickjj/dotfiles) ⭐⭐
- [ecarlson94/dotfiles](https://github.com/ecarlson94/dotfiles) - dotfiles and machine setup scripts. ⭐
- [craftzdog/dotfiles-public](https://github.com/craftzdog/dotfiles-public) ⭐⭐
