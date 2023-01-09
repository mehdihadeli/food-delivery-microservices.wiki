- [Using Type.GetType with .NET Core / Dynamically Loading .NET Standard Assemblies in .NET Core](https://jeremybytes.blogspot.com/2020/01/using-typegettype-with-net-core.html)
- [Get All Types in an Assembly](https://haacked.com/archive/2012/07/23/get-all-types-in-an-assembly.aspx/) ⭐
- [Getting Assemblies Is Harder Than You Think In C#](https://dotnetcoretutorials.com/2020/07/03/getting-assemblies-is-harder-than-you-think-in-c/) ⭐⭐
- [C# Reflection: Get *all* active assemblies in a solution?](https://stackoverflow.com/questions/851248/c-sharp-reflection-get-all-active-assemblies-in-a-solution) ⭐
- [.NET How-Tos: find all application Assemblies](https://www.davidguida.net/how-to-find-all-application-assemblies) ⭐⭐
- [How to prevent ReflectionTypeLoadException when calling Assembly.GetTypes()](https://stackoverflow.com/questions/7889228/how-to-prevent-reflectiontypeloadexception-when-calling-assembly-gettypes) ⭐
- [GetReferencedAssemblies not returning all referenced assemblies](https://mihalech.com/2016/03/22/getreferencedassemblies-not-returning-all-referenced-assemblies/) ⭐⭐
- [Best Practices for Assembly Loading](https://learn.microsoft.com/en-us/dotnet/framework/deployment/best-practices-for-assembly-loading) ⭐
- [AppDomain.GetAssemblies Method](https://learn.microsoft.com/en-us/dotnet/api/system.appdomain.getassemblies?view=net-7.0)
- [Assembly.Load Method](https://learn.microsoft.com/en-us/dotnet/api/system.reflection.assembly.load)
- [Assembly.GetExecutingAssembly Method](https://learn.microsoft.com/en-us/dotnet/api/system.reflection.assembly.getexecutingassembly)
- [Assembly.GetCallingAssembly Method](https://learn.microsoft.com/en-us/dotnet/api/system.reflection.assembly.getcallingassembly)
- [Assembly.GetExecutingAssembly()](https://johnlnelson.com/tag/assembly-getexecutingassembly/)
- [Application domains](https://learn.microsoft.com/en-us/dotnet/framework/app-domains/application-domains#application-domains-and-assemblies) ⭐
- [Back to Basics: When does a .NET Assembly Dependency get loaded](https://weblog.west-wind.com/posts/2012/Nov/03/Back-to-Basics-When-does-a-NET-Assembly-Dependency-get-loaded) ⭐⭐⭐
- [Difference between AppDomain.GetAssemblies and BuildManager.GetReferencedAssemblies](https://stackoverflow.com/questions/2477787/difference-between-appdomain-getassemblies-and-buildmanager-getreferencedassembl)
- [How can I get ApplicationPartAttribute within .net5 class library?](https://stackoverflow.com/questions/71571852/how-can-i-get-applicationpartattribute-within-net5-class-library)
- [Share controllers, views, Razor Pages and more with Application Parts](https://learn.microsoft.com/en-us/aspnet/core/mvc/advanced/app-parts)
- [Using AssemblyLoadContext for isolation, respecting transitive dependencies](https://github.com/dotnet/runtime/issues/8714) ⭐
- [Is there a way to force all referenced assemblies to be loaded in
to the app domain?](https://stackoverflow.com/questions/2384592/is-there-a-way-to-force-all-referenced-assemblies-to-be-loaded-into-the-app-doma) ⭐
- [Assembly Loadcontext](https://github.com/dotnet/runtime/blob/main/docs/design/features/assemblyloadcontext.md) ⭐
- [Understanding How Assemblies Load in C# .NET](https://michaelscodingspot.com/assemblies-load-in-dotnet/) ⭐⭐
- [How the Runtime Locates Assemblies](https://learn.microsoft.com/en-us/dotnet/framework/deployment/how-the-runtime-locates-assemblies) ⭐
- [Issue: Problem with loading AppDomiain.CurrentDomain.GetAllAsseblies() in Xunit](https://github.com/xunit/xunit/issues/2642) ⭐⭐
- Note: `AppDomain` contains loaded assemblies, but if AppDomain assemblies have a reference to other assemblies they are lazy, and it loads just needed assemblies.
- Notes: Assemblies are lazy loaded, this means they load just assemblies they need (for example in startup). So using `AppDomain.GetAssemblies()` is not reliable (it is possible to get `ReflectionTypeLoadException`, because some dependent type assembly are lazy and not loaded yet) but sometimes it works, and we are lucky.
- Note: in [Xunit](https://github.com/xunit/xunit/issues/2642) and with `dotnet test` runner instead of loading just needed assemblies lazily, it loads all referenced assemblies but in the rider test runner it works fine, with this side effect and using `AppDomiain.CurrentDomain.GetAllAsseblies()` we have more assemblies that is possible some of their internal dependencies not loaded, and it is possible to get `ReflectionTypeLoadException` and it is better [to use `GetReferencedAssemblies`](https://www.davidguida.net/how-to-find-all-application-assemblies)

``` csharp
AppDomain.CurrentDomain.GetAssemblies().ToArray();
```

In below example:
``` csharp
public class MassTransitBus : IBus
{
  public MassTransitBus(ISendEndpointProvider sendEndpointProvider, IPublishEndpoint publishEndpoint)
  {
    _sendEndpointProvider = sendEndpointProvider;
    _publishEndpoint = publishEndpoint;
  }
}
```
`MassTransitBus` class defined in the `BuildingBlocks.Integration.MassTransit` package, and it has a reference to `Masstransit` package and also `Masstransit` assembly has some lazy references to `Masstransit.Abstraction` and many other assemblies. `MassTransit` [references assemblies are lazy](https://www.davidguida.net/how-to-find-all-application-assemblies), this means that if we call it during bootstrap, and you haven’t touched at least one type per Assembly, their referenced assembly will not load until they are used (by calling a method on these reference assemblies).

Assemblies load by `AppDomain` based on their `dependency graph` and here If our code we just call `MassTransitBus constructor` because in this dependency graph we just have a reference to `Masstransit.Abstraction`, only this Assembly load in `AppDomain` and other 2 MassTransit assemblies will not load until they use by one of their methods or constructors by Jit. Assembly will add to AppDomain dynamically by Jit when visit one of assembly method of constructor.

We could load all reference assemblies for `BuildingBlocks.Integration.MassTransit` package manually if we need them in our code dynamically, by using `GetReferencedAssemblies` method, and it will load `Masstransit.Abstraction`, `Masstransit`, `Masstransit.RabbitMQ` assemblies.

We could load all references assembly with using this helper function, and load all `references` assemblies `explicitly` with `Assembly.Load(reference)`:

```  csharp
ReflectionUtilities.GetAllReferencedAssemblies(Assembly.GetCallingAssembly()).ToArray();

public static IEnumerable<Assembly> GetAllReferencedAssemblies(Assembly? rootAssembly)
{
	var list = new HashSet<string>();
	var stack = new Stack<Assembly?>();

	var root = rootAssembly ?? Assembly.GetEntryAssembly();
	stack.Push(root);

	do
	{
		var asm = stack.Pop();

		if (asm == null)
			break;

		yield return asm;

		foreach (var reference in asm.GetReferencedAssemblies())
		{
			if (!list.Contains(reference.FullName))
			{
				// loading assemblies explicitly, because assemblies are loaded lazily
				stack.Push(Assembly.Load(reference));
				list.Add(reference.FullName);
			}
		}
	}
	while (stack.Count > 0);
}
```
