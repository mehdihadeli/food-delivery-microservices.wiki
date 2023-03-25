# Articles
- [Setting up MongoDB to Use Standard GUIDs in C#](https://kevsoft.net/2022/02/18/setting-up-mongodb-to-use-standard-guids-in-csharp.html)
- [Storing GUIDs as strings in MongoDB with C#](https://kevsoft.net/2020/06/25/storing-guids-as-strings-in-mongodb-with-csharp.html)
- [DDD Values Types in C# with MongoDB](https://kevsoft.net/2022/01/03/ddd-values-types-in-csharp-with-mongodb.html)
- [How do I detect whether a mongodb serializer is already registered?](https://stackoverflow.com/questions/21386347/how-do-i-detect-whether-a-mongodb-serializer-is-already-registered)
- [What is new way of setting DateTimeSerializationOptions.Defaults in mongodb c# driver?](https://stackoverflow.com/questions/16185262/what-is-new-way-of-setting-datetimeserializationoptions-defaults-in-mongodb-c-sh)
- [Serialization](http://mongodb.github.io/mongo-csharp-driver/2.18/reference/bson/serialization/)
- [GuidSerializer changes](http://mongodb.github.io/mongo-csharp-driver/2.18/reference/bson/guidserialization/serializerchanges/guidserializerchanges/)
- [Implementing CRUD operations with ASP.NET Core Web API and Mongo DB](https://dotnetthoughts.net/implementing-crud-operations-with-webapi-and-mongodb/) ⭐
- [NoSQL – MongoDB Repository Implementation in .NET Core with Unit Testing example](https://www.thecodebuzz.com/mongodb-repository-implementation-unit-testing-net-core-example/) ⭐
- [Unit Testing and Mock MongoDB DbContext in ASP.NET Core](https://www.thecodebuzz.com/unit-testing-mocking-dbcontext-mongo-db-asp-net-core/) ⭐
- [Unit Testing and Mocking MongoDB Extension Method in ASP.NET Core](https://www.thecodebuzz.com/mongodb-driver-mocking-unit-testing-iasynccursor-async-method-part1/) ⭐

# Videos
- [Making MongoDB Easy for Entity Framework Users with MongoFramework](https://www.youtube.com/watch?v=qsFyJSCz50Q) ⭐

# Notes
 - we might get this error "there is already a serializer registered for type". Because we cannot register the same type of serializer 2 times. But we can write our own serializer and register it with `RegisterSerializationProvider`, this serializer will work `before default serializers`.
- the serializers registrations and conventions should call just `once` in the whole of the application, otherwise we get error

# Libraries
- [https://github.com/alexandre-spieser/mongodb-generic-repository](https://github.com/alexandre-spieser/mongodb-generic-repository)
- [https://github.com/TurnerSoftware/MongoFramework](https://github.com/TurnerSoftware/MongoFramework)
- [https://github.com/dj-nitehawk/MongoDB.Entities](https://github.com/dj-nitehawk/MongoDB.Entities)
- [https://github.com/Parkbee/mongo-db](https://github.com/Parkbee/mongo-db)
- [https://github.com/brunobritodev/MongoDB-RepositoryUoWPatterns](https://github.com/brunobritodev/MongoDB-RepositoryUoWPatterns)

# Samples
- [https://github.com/dj-nitehawk/MongoWebApiStarter](https://github.com/dj-nitehawk/MongoWebApiStarter)
- [https://github.com/anuraj/BookStoreApi](https://github.com/anuraj/BookStoreApi)
- [https://github.com/dj-nitehawk/MongoDB-Entities-Repository-Pattern](https://github.com/dj-nitehawk/MongoDB-Entities-Repository-Pattern)