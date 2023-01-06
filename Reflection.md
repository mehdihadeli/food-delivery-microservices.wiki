- [Using Type.GetType with .NET Core / Dynamically Loading .NET Standard Assemblies in .NET Core](https://jeremybytes.blogspot.com/2020/01/using-typegettype-with-net-core.html)
- Note: `AppDomain` contains loaded assemblies, but if AppDomain assemblies have a reference to other assemblies they are lazy.
- Notes: Assemblies are lazy loaded, so using `AppDomain.GetAssemblies()` is not reliable (it is possible to get `ReflectionTypeLoadException`, because some dependent type assembly are lazy and not loaded yet).

``` csharp
AppDomain.CurrentDomain.GetAssemblies().ToArray();
```

In [below example](https://haacked.com/archive/2012/07/23/get-all-types-in-an-assembly.aspx/):
``` csharp
public class Foo : Bar // Bar defined in another unavailable assembly
{
}
```
The class `Foo` derives from a class `Bar`, but `Bar` is defined in another assembly (not loaded yet because of lazy assembly). 

Instead, we could load all references assembly with using this helper function, and load all `references` assemblies `explicitly` with `Assembly.Load(reference)`:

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
- [Application domains](https://learn.microsoft.com/en-us/dotnet/framework/app-domains/application-domains#application-domains-and-assemblies) ⭐
- [Back to Basics: When does a .NET Assembly Dependency get loaded](https://weblog.west-wind.com/posts/2012/Nov/03/Back-to-Basics-When-does-a-NET-Assembly-Dependency-get-loaded) ⭐⭐⭐
- [Assembly.GetExecutingAssembly()](https://johnlnelson.com/tag/assembly-getexecutingassembly/)