# Articles

- [Get started with Swashbuckle and ASP.NET Core](https://learn.microsoft.com/en-us/aspnet/core/tutorials/getting-started-with-swashbuckle) ⭐
- [OpenAPI support in minimal API apps](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/minimal-apis/openapi) ⭐
- [Generate C# client for OpenAPI - NSwag](https://kaylumah.nl/2021/05/23/generate-csharp-client-for-openapi.html) ⭐⭐
- [OpenAPI Specification on by default](https://learn.microsoft.com/en-us/aspnet/core/release-notes/aspnetcore-5.0?view=aspnetcore-5.0#openapi-specification-on-by-default)
- [Open API support for ASP.NET Core Minimal API](https://dotnetthoughts.net/openapi-support-for-aspnetcore-minimal-webapi/)
- [What is AddEndpointsApiExplorer in ASP.NET Core 6 - StackOverflow](https://stackoverflow.com/questions/71932980/what-is-addendpointsapiexplorer-in-asp-net-core-6) ⭐
- [What is AddEndpointsApiExplorer in ASP.NET Core 6](https://blog.devgenius.io/what-is-addendpointsapiexplorer-in-asp-net-core-6-64ba52d15979) ⭐
- [OpenAPI vs. Swagger](https://learn.microsoft.com/en-us/aspnet/core/tutorials/web-api-help-pages-using-swagger?view=aspnetcore-5.0#openapi-vs-swagge)
- [Multiple authorization scheme in Swagger UI in .NET core](https://medium.com/@niteshsinghal85/assign-specific-authorization-scheme-to-endpoint-in-swagger-ui-in-net-core-cd84d2a2ebd7)
- [How to make ASP.NET Core API Documentation using Swagger and ReDoc (.NET 6)](https://christian-schou.dk/how-to-make-api-documentation-using-swagger/)
- [Understanding Swagger integration in .NET Core](https://www.code4it.dev/blog/swagger-integration)
- [ASP.NET Core Versioning: MVC APIs](https://im5tu.io/article/2022/09/asp.net-core-versioning-mvc-apis/) ⭐
- [ASP.NET Core Versioning: Minimal APIs](https://im5tu.io/article/2022/10/asp.net-core-versioning-minimal-apis/) ⭐
- [API Versioning with ASP.NET Core 6.0 Minimal APIs](https://dotnetthoughts.net/aspnetcore-api-versioning-with-net-6-minimal-apis/)
- [Versioning ASP.NET Core MVC & Minimal APIs](https://www.youtube.com/watch?v=YRJGKyzjFlY) ⭐
- [Issue: WithSummary and WithDescription deson't work in minimal api](https://github.com/dotnet/aspnetcore/issues/45082)
- [Issue: Using WithSummary() for Minimal API endpoints does not render when using Swashbuckle.AspNetCore](https://github.com/dotnet/aspnetcore/issues/40753)
- [Issue: Add support for WithSummary and WithDescription metadata](https://github.com/domaindrivendev/Swashbuckle.AspNetCore/pull/2414)
- [Contract first OpenAPI development (but still use Swagger UI with ASP.NET Core)](https://blog.codingmilitia.com/2023/04/02/contract-first-openapi-development-but-still-use-swagger-ui-with-asp.net-core/)
- [Generate C# client for OpenAPI](https://kaylumah.nl/2021/05/23/generate-csharp-client-for-openapi.html)
- [NSwag.MSBuild](https://github.com/RicoSuter/NSwag/wiki/NSwag.MSBuild) ⭐
- [NSwag Configuration Document](https://github.com/RicoSuter/NSwag/wiki/NSwag-Configuration-Document) ⭐
- [Generating HTTP API clients using dotnet tools and Visual Studio Connected Services](https://dotnetthoughts.net/generating-http-api-clients-using-dotnet-tools/)
- [Generating HTTP API clients using Visual Studio Connected Services](https://devblogs.microsoft.com/dotnet/generating-http-api-clients-using-visual-studio-connected-services/)
- [.NET OpenAPI tool command reference and installation](https://learn.microsoft.com/en-us/aspnet/core/web-api/microsoft.dotnet-openapi)
- [Using OpenApiReference To Generate Open API Client Code](https://stevetalkscode.co.uk/openapireference-commands) ⭐⭐
- [OpenApiReference Elements](https://github.com/dotnet/aspnetcore/blob/main/src/Tools/Extensions.ApiDescription.Client/src/build/Microsoft.Extensions.ApiDescription.Client.props#L65)
- [How to generate a swagger.json file on build in .NET core](https://medium.com/@woeterman_94/how-to-generate-a-swagger-json-file-on-build-in-net-core-fa74eec3df1) 

# Samples
- [https://github.com/dotnet/aspnet-api-versioning/tree/main/examples/AspNetCore/WebApi](https://github.com/dotnet/aspnet-api-versioning/tree/main/examples/AspNetCore/WebApi) ⭐⭐
- [https://github.com/joaofbantunes/MinimalVersionedOpenApiSample](https://github.com/joaofbantunes/MinimalVersionedOpenApiSample)
- [joaofbantunes/SwaggerUiWithoutGenSample](https://github.com/joaofbantunes/SwaggerUiWithoutGenSample)
- [https://github.com/kaylumah/GenerateCSharpClientForOpenAPI](https://github.com/kaylumah/GenerateCSharpClientForOpenAPI)

# Notes
- adding custom description to response status code possible with `WithOpenApi()` method [Issue registered here](https://github.com/dotnet/aspnetcore/issues/45871):
``` csharp
endpoints.MapPost("/", CreateProducts)
.WithOpenApi(operation => new(operation)
{
	Summary = "Creating a New Product",
        Description = "Creating a New Product",
        operation.Responses[StatusCodes.Status401Unauthorized].Description = "UnAuthorized request.";
        operation.Responses[StatusCodes.Status400BadRequest].Description = "Invalid input for creating product.";
})
.RequireAuthorization()
 .Produces<CreateProductResponse>(StatusCodes.Status201Created)
 .Produces<StatusCodeProblemDetails>(StatusCodes.Status401Unauthorized)
 .Produces<StatusCodeProblemDetails>(StatusCodes.Status400BadRequest)
.WithName("CreateProduct")
.WithDisplayName("Create a new product.");
```

[Swashbuckle.AspNetCore.Annotations](https://www.nuget.org/packages/Swashbuckle.AspNetCore.Annotations) package also support this functionality with following code:

``` csharp
 endpoints.MapPost("/", CreateProducts)
.WithOpenApi(operation => new(operation)
{
	Summary = "Creating a New Product", Description = "Creating a New Product"
})
.RequireAuthorization()
.WithName("CreateProduct")
.WithDisplayName("Create a new product.")
.WithMetadata(new SwaggerResponseAttribute(
	StatusCodes.Status401Unauthorized,
	"UnAuthorized request.",
	typeof(StatusCodeProblemDetails)))
.WithMetadata(new SwaggerResponseAttribute(
	StatusCodes.Status400BadRequest,
	"Invalid input for creating product.",
	typeof(StatusCodeProblemDetails)))
.WithMetadata(
	new SwaggerResponseAttribute(
		StatusCodes.Status201Created,
		"Product created successfully.",
		typeof(CreateProductResponse)));
```
