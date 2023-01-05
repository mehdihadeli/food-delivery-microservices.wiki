- [Using Type.GetType with .NET Core / Dynamically Loading .NET Standard Assemblies in .NET Core](https://jeremybytes.blogspot.com/2020/01/using-typegettype-with-net-core.html)
- Notes: Assemblies are lazy loaded, so using `AppDomain.GetAssemblies()` is not reliable (it is possible to get `ReflectionTypeLoadException`, because some dependent type assembly are lazy and not loaded yet).

``` csharp
AppDomain.CurrentDomain.GetAssemblies().ToArray();
```
Instead, we could load all references assembly with using:

```  csharp
ReflectionUtilities.GetAllReferencedAssemblies(Assembly.GetCallingAssembly()).ToArray();
```
- [Get All Types in an Assembly](https://haacked.com/archive/2012/07/23/get-all-types-in-an-assembly.aspx/) ⭐
- [Getting Assemblies Is Harder Than You Think In C#](https://dotnetcoretutorials.com/2020/07/03/getting-assemblies-is-harder-than-you-think-in-c/) ⭐⭐
- [C# Reflection: Get *all* active assemblies in a solution?](https://stackoverflow.com/questions/851248/c-sharp-reflection-get-all-active-assemblies-in-a-solution) ⭐
- [.NET How-Tos: find all application Assemblies](https://www.davidguida.net/how-to-find-all-application-assemblies) ⭐⭐
- [How to prevent ReflectionTypeLoadException when calling Assembly.GetTypes()](https://stackoverflow.com/questions/7889228/how-to-prevent-reflectiontypeloadexception-when-calling-assembly-gettypes) ⭐