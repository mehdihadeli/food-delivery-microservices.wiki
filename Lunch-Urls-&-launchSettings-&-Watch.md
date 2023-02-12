# Articles
- [5 ways to set the URLs for an ASP.NET Core app](https://andrewlock.net/5-ways-to-set-the-urls-for-an-aspnetcore-app/) ⭐⭐
- [How to get ASP.NET Core server URLs](https://swimburger.net/blog/dotnet/how-to-get-aspdotnet-core-server-urls) ⭐⭐
- [How to get the full public URL of ASP.NET Core](https://swimburger.net/blog/dotnet/how-to-get-the-full-public-url-of-aspdotnet-core)
- [.NET Watch Launch Setting Profile For ASP.NET Core](https://khalidabuhakmeh.com/dotnet-watch-launchsetting-for-aspnet-core) ⭐
- [Developing ASP.NET Core apps in Docker - Live Recompilation](https://tymisko.hashnode.dev/developing-aspnet-core-apps-in-docker-live-recompilation) ⭐
- [Using .NET Core launchSettings.json to run/debug apps in Rider](https://blog.jetbrains.com/dotnet/2018/11/08/using-net-core-launchsettings-json-rundebug-apps-rider/)
- [`dotnet run`](https://learn.microsoft.com/en-us/dotnet/core/tools/dotnet-run#workload-manifest-downloads)
- [Development and launchSettings.json](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/environments?development-and-launchsettingsjson) ⭐
- [Using .NET Core launchSettings.json to run/debug apps in Rider](https://blog.jetbrains.com/dotnet/2018/11/08/using-net-core-launchsettings-json-rundebug-apps-rider/) ⭐
- [Add support for specifying `launch profile` to dotnet `watch run`](https://github.com/dotnet/sdk/pull/25832)
- [Problem with `dotnet watch` and `launchSettings.json`](https://github.com/dotnet/aspnetcore/issues/46596)
- [Introducing the .NET Hot Reload experience for editing code at runtime](https://devblogs.microsoft.com/dotnet/introducing-net-hot-reload/) ⭐
- [.NET Hot Reload support for ASP.NET Core](https://learn.microsoft.com/en-us/aspnet/core/test/hot-reload) ⭐
- [Develop ASP.NET Core apps using a file watcher](https://learn.microsoft.com/en-us/aspnet/core/tutorials/dotnet-watch) ⭐⭐
- [Use multiple environments in ASP.NET Core](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/environments?view=aspnetcore-7.0)

# Notes
- commandName `Executable` for using [watch](https://khalidabuhakmeh.com/dotnet-watch-launchsetting-for-aspnet-core) in `launchSettings.json` only supports by `IDEs` not CLI with using `dotnet run -lp <profile_name>`
- if in `dotnet watch <command>` we [don't specify child](https://learn.microsoft.com/en-us/dotnet/core/tools/dotnet-watch#arguments) `command` default is `run`