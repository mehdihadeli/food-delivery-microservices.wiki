
# Articles
- [`Debug containerized` apps](https://code.visualstudio.com/docs/containers/debug-common) ⭐
- [`Debugging` in VSCode](https://code.visualstudio.com/docs/editor/debugging) ⭐
- [Integrate with External Tools via `Tasks`](https://code.visualstudio.com/docs/editor/tasks) ⭐
- [`Schema` for tasks.json](https://code.visualstudio.com/docs/editor/tasks-appendix#_schema-for-tasksjson)
- [Task `Provider`](https://code.visualstudio.com/api/extension-guides/task-provider)
- [Configuring launch.json for C# debugging](https://github.com/OmniSharp/omnisharp-vscode/blob/master/debugger-launchjson.md)
- [Customize the Docker extension](https://code.visualstudio.com/docs/containers/reference) ⭐
- [How to Debug Dockerized .NET Core Apps in VS Code](https://www.freecodecamp.org/news/how-to-debug-dockerized-net-core-apps-in-vs-code/) ⭐
- [Showing errors in docker file in docker-run](https://github.com/microsoft/vscode-docker/issues/3831) ⭐
- [DEBUGGING YOUR .NET CORE IN DOCKER APPLICATIONS WITH VS CODE](https://www.aaron-powell.com/posts/2019-04-04-debugging-dotnet-in-docker-with-vscode/) ⭐
- [Remote debug your ASP.NET Core container on OpenShift with Visual Studio Code](https://developers.redhat.com/blog/2017/10/23/remote-debug-asp-net-core-container-openshift-visual-studio-code)
- [Debugging Windows Subsystem for Linux](https://github.com/OmniSharp/omnisharp-vscode/wiki/Windows-Subsystem-for-Linux)  ⭐
- [Attaching to remote processes](https://github.com/OmniSharp/omnisharp-vscode/wiki/Attaching-to-remote-processes)  ⭐
- [Remote Debugging On Linux Arm](https://github.com/OmniSharp/omnisharp-vscode/wiki/Remote-Debugging-On-Linux-Arm)  ⭐
- [How to debug a .NET Core app in Docker with VSCode](https://www.richard-banks.org/2018/07/debugging-core-in-docker.html)
- [How to properly override the ENTRYPOINT using docker run](https://oprea.rocks/blog/how-to-properly-override-the-entrypoint-using-docker-run) ⭐
- [ENTRYPOINT (default command to execute at runtime)](https://docs.docker.com/engine/reference/run/#entrypoint-default-command-to-execute-at-runtime) ⭐
- [Showing errors in docker file in docker-run #3831](https://github.com/microsoft/vscode-docker/issues/3831)
- [Debugging into .NET container fails when OutputPath is set to absolute path #3597](https://github.com/microsoft/vscode-docker/issues/3597)

# Videos
- [Debugging .NET Core in Docker with VSCode](https://www.youtube.com/watch?v=ds2bud0ZYTY) ⭐
- [Debug docker container | live debug docker image using VsCode](https://www.youtube.com/watch?v=k0hpant9wXo) 

# Samples
- [microsoft/vscode-extension-samples](https://github.com/microsoft/vscode-extension-samples) - Sample code illustrating the VS Code extension API.
- [thehaseebahmed/vscode-dotnet-docker-debug](https://github.com/thehaseebahmed/vscode-dotnet-docker-debug)
- [the-nerbs/docker-debug-repro](https://github.com/the-nerbs/docker-debug-repro)

# Notes
- `docker exec -it docker-remote-debugging bash` for interact with container
- install debugger on wsl with `curl -sSL https://aka.ms/getvsdbgsh | bash /dev/stdin -v vs2019 -l ~/vsdbg` in ubuntu home path `/home/mehdi/vsdbg` or in git bash in windows `/c/Users/mehdi/vsdbg` path 
- connecting `vsdbg debugger` to `docker container` with using vsdbg inner container and ssh to our `local source code`
- `pipeTransport` will run `exec -i <container name> /vsdbg/vsdbg ` inner container
- `dockerRun.volumes`Adds the following volumes as required: the local application folder, the source folder, the debugger folder, the NuGet package folder, and NuGet fallback folder.
- `docker-build` task only builds [target](https://docs.docker.com/engine/reference/commandline/build/#target) stage here `base` stage without any `entrypoint` for running container and other stages will skip and after running container in the launch settings, debugger will run inner container with `docker exec -i catalogs-dev /remote_debugger/vsdbg` and `vsdbg` command. Our container `app/` working directory mapped to local `ECommerce.Services.Catalogs.Api` folder and will launch project with `appProject` attribute configuration on our launch settings setting ([see extension code](https://github.com/microsoft/vscode-docker/blob/aa14007a4c294255fa8abe167849b394cd6e10b1/src/debugging/netcore/NetCoreDebugHelper.ts#L107))
- when we `run` app `dll`, inner `api project` working directory (will resolve to current working directory for app) that contains appsetings.json files or inner `bin directory` because when run app dll in this directory `app working directory` and `current working directory` will be set bin and because appsettings.json are there, so app can find this `appsettings.json` files in current working directory but if we run app dll outside this directories app current working directory will be changed, and it can't find `appsettings.json` files in current working directory, so we should explicitly specify working dir in `cwd`, this problem doesn't exist for `.csproj files` and their working dir always resolve `correctly` based on `api project`
- To debug programs built on computers other than the Visual Studio Code computer (the dll and its pdbs are on the container), Visual Studio Code needs to be hold how to map file paths (SourceMap attribute), actually it maps path inner container pdbs to local path. This rule tells the debugger to change any `file paths` in `container pdbs` from `source` in SourceMap (`container pdb path`) to `target` in SourceMap (our `local code`) and replace it with the `local code` path. Paths in the `containers pdbs`, built and get from path during `dotnet build` in the dockerfile.
- In `debug docker run` we use `full build image` for `debugging`, but we change dcoker file `entrypoint` during `docker run` for preventing run docker container in docker run and then in our launch.json we launch our app inner container with connecting to `catalogs-debug` container with `pipeTransport` and `vsdbg` (internally use dcoker exec and run vsdb on container) and then with using coreclr type and program to run, it will run this program with `dotnet run` by coreclr and passed `args` 
- In `docker run base` with using `base image`, we use `base` image directly for running app, and we don't have any source code and nuggets and entrypoint (so our container not be launch) in base layer we should map them with volume to access in running time for entrypoint. App will run with `pipeTransport` and type `coreclr` and after connecting to container will launch specified `program` with `dotnet run` with using coreclr on the container and pass `args` to it. Our mapped debug dll (not published dll, with publish dll dependent assemblies are there also) doesn't have all dependent assemblies and in this layer, and we don't have nuggets, so we can get nuggets that mapped from host machine with volume in `docker run` or `docker-compose up` and pass it to --additionalProbingPath and our enrypoint in lunching program. For example `dotnet <application.dll> --additionalProbingPath /root/nuget/packages --additionalProbingPath ~/.nuget/packages`
    