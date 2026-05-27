---
name: odata-developer
description: "OData developer skill for Microsoft.AspNetCore.OData. Use when: implementing OData APIs in ASP.NET Core; building EDM models; customizing serialization or deserialization; configuring routing conventions; writing OData controllers or minimal API endpoints; adding $filter $select $expand $orderby $count; implementing PATCH with Delta; testing OData services; extending the OData pipeline; integrating with Entity Framework Core; IQueryable EF Core OData; owned entities AsNoTracking lazy loading concurrency ETags."
---

# OData Developer Skill

`Microsoft.AspNetCore.OData` v8+. Never use legacy patterns (`MapODataServiceRoute`, `app.UseMvc()`). Load the relevant reference file — each one is self-contained.

## Reference Guides

| Load when … | File |
|---|---|
| Registering OData, `AddOData`, `ODataOptions`, `AddRouteComponents`, startup | [setup.md](./references/setup.md) |
| Defining entity types, complex types, enums, functions, actions, navigation | [edm-model.md](./references/edm-model.md) |
| Writing `ODataController`, CRUD, `Delta<T>`, `[EnableQuery]`, Minimal API | [controllers.md](./references/controllers.md) |
| Routing conventions, `IODataControllerActionConvention`, attribute routing, `$batch` | [routing.md](./references/routing.md) |
| Overriding serializers/deserializers, `ODataResourceSerializer`, `IODataSerializerProvider` | [serialization.md](./references/serialization.md) |
| `IQueryable<T>`, `AsNoTracking`, `$expand` with EF Core, concurrency, ETags | [entity-framework.md](./references/entity-framework.md) |
| Unit, integration (`WebApplicationFactory`), E2E tests | [testing.md](./references/testing.md) |
| All overridable services, routing/query extension points, namespace map | [extension-points.md](./references/extension-points.md) |

## Steps

1. Define EDM → [edm-model.md](./references/edm-model.md)
2. Register + startup → [setup.md](./references/setup.md)
3. EF Core DbContext (disable lazy loading, `AsNoTracking`) → [entity-framework.md](./references/entity-framework.md)
4. Write controllers → [controllers.md](./references/controllers.md)
5. Custom routing / serialization / tests → [routing.md](./references/routing.md) · [serialization.md](./references/serialization.md) · [testing.md](./references/testing.md)
