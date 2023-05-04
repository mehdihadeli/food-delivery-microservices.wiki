# DDD

## Articles
- [Domain-Driven Design: Everything You Always Wanted to Know About it, But Were Afraid to Ask](https://medium.com/ssense-tech/domain-driven-design-everything-you-always-wanted-to-know-about-it-but-were-afraid-to-ask-a85e7b74497a) ⭐⭐
- [DDD Beyond the Basics: Mastering Multi-Bounded Context Integration](https://medium.com/ssense-tech/ddd-beyond-the-basics-mastering-multi-bounded-context-integration-ca0c7cec6561) ⭐
- [DDD Beyond the Basics: Mastering Aggregate Design](https://medium.com/ssense-tech/ddd-beyond-the-basics-mastering-aggregate-design-26591e218c8c) ⭐
- [How to create better code using Domain-Driven Design](https://www.altkomsoftware.com/blog/create-better-code-using-domain-driven-design/)
- [https://dev.to/salah856/implementing-domain-driven-design-part-i-5a72](https://dev.to/salah856/implementing-domain-driven-design-part-i-5a72)
- [https://github.com/ddd-crew/ddd-starter-modelling-process](https://github.com/ddd-crew/ddd-starter-modelling-process)
- [DDD Part 1: Strategic Domain-Driven Design](https://vaadin.com/blog/ddd-part-1-strategic-domain-driven-design)
- [DDD Part 2: Tactical Domain-Driven Design](https://vaadin.com/blog/ddd-part-2-tactical-domain-driven-design)
- [DDD Part 3: Domain-Driven Design and the Hexagonal Architecture](https://vaadin.com/blog/ddd-part-3-domain-driven-design-and-the-hexagonal-architecture)
- [Specification Pattern vs Always-Valid Domain Model](https://enterprisecraftsmanship.com/posts/specification-pattern-always-valid-domain-model/)
- [https://github.com/kgrzybek/modular-monolith-with-ddd](https://github.com/kgrzybek/modular-monolith-with-ddd/blob/master/src/Modules/Administration/Domain/MeetingGroupProposals/MeetingGroupProposal.cs#L55)
- [https://github.com/ardalis/DDD-NoDuplicates](https://github.com/ardalis/DDD-NoDuplicates)
- [https://github.com/vkhorikov/DddAndEFCore](https://github.com/vkhorikov/DddAndEFCore)
- [Domain Driven Design - ABP](https://docs.abp.io/en/abp/latest/Domain-Driven-Design)
- [Entity Best Practices & Conventions](https://docs.abp.io/en/abp/latest/Best-Practices/Entities)
- [Implementing Domain Driven Design](https://docs.abp.io/en/abp/4.0/Domain-Driven-Design-Implementation-Guide)
- [https://github.com/CodelyTV/csharp-ddd-skeleton](https://github.com/CodelyTV/csharp-ddd-skeleton)
- [vaadin - ddd-part-1-strategic-domain-driven-design](https://vaadin.com/blog/ddd-part-1-strategic-domain-driven-design)
- [https://github.com/RailsEventStore/ecommerce](https://github.com/RailsEventStore/ecommerce)
- [https://github.com/pdevito3/PeakLimsApi](https://github.com/pdevito3/PeakLimsApi)
- [Entity types with constructors](https://learn.microsoft.com/en-us/ef/core/modeling/constructors)
- [Using Factory method instead of Constuctor](https://github.com/kgrzybek/modular-monolith-with-ddd/discussions/214)
- [Notes about C# records and Nullable Reference Types](https://event-driven.io/en/notes_about_csharp_records_and_nullable_reference_types/)
- [Using strongly-typed entity IDs to avoid primitive obsession](https://andrewlock.net/series/using-strongly-typed-entity-ids-to-avoid-primitive-obsession/)
- [Ordering with Multiple constructors in the Entity type](https://github.com/dotnet/efcore/issues/29940)
- [Leaking Value Objects from your Domain](https://codeopinion.com/leaking-value-objects-from-your-domain/) ⭐
- [Why we Avoid Putting Value Objects in Events](https://buildplease.com/pages/vos-in-events/) ⭐
- [Domain-Driven Design: Domain Events and Integration Events in .Net](https://betterprogramming.pub/domain-driven-design-domain-events-and-integration-events-in-net-5a2a58884aaa) ⭐
- [Domain-Driven Design: A Walkthrough of Building an Aggregate](https://betterprogramming.pub/domain-driven-design-a-walkthrough-of-building-an-aggregate-c84113aa9975) ⭐

## Notes
- we should do validation inner factory method instead of constructor
- [Kamil Twitter: ](https://twitter.com/kamgrzybek/status/1331580335939842048?s=20) If you put validation in ctor and this ctor is used by your infrastructure to instantiate your persisted object then when you change validation you could not be able to load this object. This is why FactoryMethod is better. The second reason is that method has a *name*, ctor not.
- [Kamil Twitter: ](https://twitter.com/kamgrzybek/status/1280877691256942597)
1. Pass all names as you described
2. Pass all names which have the same entity name
3. Pass an interface called IUniquenessChecker which will return the number of entities with that name
4. Pass the function <name, number> (the same as 3 but the more functional way)
5. Aggregate

## Videos
- [Leaking Value Objects from your Domain](https://www.youtube.com/watch?v=CdanF8PWJng) ⭐

