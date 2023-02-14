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

## Notes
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

# VSCode
- [`Debug containerized` apps](https://code.visualstudio.com/docs/containers/debug-common) ⭐
- [`Debugging` in VSCode](https://code.visualstudio.com/docs/editor/debugging) ⭐
- [Integrate with External Tools via `Tasks`](https://code.visualstudio.com/docs/editor/tasks) ⭐
- [`Schema` for tasks.json](https://code.visualstudio.com/docs/editor/tasks-appendix#_schema-for-tasksjson)
- [Task `Provider`](https://code.visualstudio.com/api/extension-guides/task-provider)
- [Configuring launch.json for C# debugging](https://github.com/OmniSharp/omnisharp-vscode/blob/master/debugger-launchjson.md)
- [Customize the Docker extension](https://code.visualstudio.com/docs/containers/reference) ⭐
- [How to Debug Dockerized .NET Core Apps in VS Code](https://www.freecodecamp.org/news/how-to-debug-dockerized-net-core-apps-in-vs-code/) ⭐
- [Demystifying Docker: .NET 6 on Docker + Docker Debugging](https://amelspahic.com/net-6-on-docker-with-debugging) ⭐

## Videos
- [Debug docker container | live debug docker image using VsCode](https://www.youtube.com/watch?v=k0hpant9wXo) ⭐⭐

## Samples
- [microsoft/vscode-extension-samples](https://github.com/microsoft/vscode-extension-samples) - Sample code illustrating the VS Code extension API.
- [thehaseebahmed/vscode-dotnet-docker-debug](https://github.com/thehaseebahmed/vscode-dotnet-docker-debug)
- [the-nerbs/docker-debug-repro](https://github.com/the-nerbs/docker-debug-repro)

## Notes
- `dockerRun.volumes`Adds the following volumes as required: the local application folder, the source folder, the debugger folder, the NuGet package folder, and NuGet fallback folder.

# Rider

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

