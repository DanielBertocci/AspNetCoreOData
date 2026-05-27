# Serialization and Deserialization in Microsoft.AspNetCore.OData

## Architecture Overview

OData uses its own formatter pipeline rather than ASP.NET Core's default JSON pipeline when controllers derive from `ODataController` or when OData route metadata is present.

```
Request body
  └──► ODataInputFormatter
           └──► IODataDeserializerProvider.GetODataDeserializer(type, request)
                    └──► IODataEdmTypeDeserializer.ReadAsync(...)

Controller action result
  └──► ODataOutputFormatter
           └──► IODataSerializerProvider.GetODataPayloadSerializer(type, request)
                    └──► IODataSerializer.WriteObjectAsync(...)
```

**Key principle**: Serializers and deserializers are registered as **per-route** services inside the DI container associated with each route component. To customize them, replace them in `configureServices` when calling `AddRouteComponents`.

---

## Serialization

### Serializer Hierarchy

| Class | Purpose | Payload Kind |
|---|---|---|
| `ODataResourceSerializer` | Entity / complex type | `Resource` |
| `ODataResourceSetSerializer` | Collection of entities/complex types | `ResourceSet` |
| `ODataDeltaResourceSetSerializer` | Delta feed (change tracking) | `DeltaResourceSet` |
| `ODataPrimitiveSerializer` | Primitive values | `Value`, `Property` |
| `ODataEnumSerializer` | Enum values | `Value`, `Property` |
| `ODataCollectionSerializer` | Collection of primitives/enums | `Collection` |
| `ODataErrorSerializer` | `ODataError` / `SerializableError` | `Error` |
| `ODataEntityReferenceLinkSerializer` | `$ref` (single link) | `EntityReferenceLink` |
| `ODataEntityReferenceLinksSerializer` | `$ref` (multiple links) | `EntityReferenceLinks` |
| `ODataMetadataSerializer` | `$metadata` | `MetadataDocument` |
| `ODataServiceDocumentSerializer` | `/` service document | `ServiceDocument` |
| `ODataRawValueSerializer` | Raw property values (`/$value`) | `RawValue` |

### Customizing `ODataResourceSerializer`

This is the most commonly customized serializer. Override virtual methods to inject custom logic:

```csharp
public class MyResourceSerializer : ODataResourceSerializer
{
    public MyResourceSerializer(IODataSerializerProvider serializerProvider)
        : base(serializerProvider)
    { }

    // Override to add/remove/rename ODataProperty instances before writing
    public override ODataResource CreateResource(SelectExpandNode selectExpandNode, ResourceContext resourceContext)
    {
        ODataResource resource = base.CreateResource(selectExpandNode, resourceContext);
        // Add a dynamic property not in the EDM model (open types)
        resource.Properties = resource.Properties.Append(
            new ODataProperty { Name = "ComputedField", Value = new ODataPrimitiveValue(42) });
        return resource;
    }

    // Override to control which navigation links are written
    public override ODataNestedResourceInfo CreateNavigationLink(
        IEdmNavigationProperty navigationProperty, ResourceContext resourceContext)
    {
        // return null to skip this navigation link
        return base.CreateNavigationLink(navigationProperty, resourceContext);
    }

    // Override to compute a custom edit link
    public override Uri CreateSelfLink(ResourceContext resourceContext, bool isEditLink)
    {
        return base.CreateSelfLink(resourceContext, isEditLink);
    }
}
```

### Customizing `IODataSerializerProvider`

Replace the provider to route to custom serializers:

```csharp
public class MySerializerProvider : ODataSerializerProvider
{
    public MySerializerProvider(IServiceProvider serviceProvider)
        : base(serviceProvider)
    { }

    public override IODataEdmTypeSerializer GetEdmTypeSerializer(IEdmTypeReference edmType)
    {
        if (edmType.IsEntity())
        {
            // return a custom serializer for all entities
            return serviceProvider.GetRequiredService<MyResourceSerializer>();
        }
        return base.GetEdmTypeSerializer(edmType);
    }
}
```

Register per route:

```csharp
services.AddControllers().AddOData(opt =>
{
    opt.AddRouteComponents("v1", model, svcs =>
    {
        svcs.AddSingleton<IODataSerializerProvider, MySerializerProvider>();
        svcs.AddSingleton<MyResourceSerializer>();
    });
});
```

### SelectExpandNode

`SelectExpandNode` captures which properties/navigations are selected/expanded for a given resource. The serializer uses it to decide what to write. You rarely need to override it, but you can override `CreateSelectExpandNode` in `ODataResourceSerializer`.

---

## Deserialization

### Deserializer Hierarchy

| Class | Purpose | Payload Kind |
|---|---|---|
| `ODataResourceDeserializer` | Entity / complex type | `Resource` |
| `ODataResourceSetDeserializer` | Collection of entities/complex types | `ResourceSet` |
| `ODataDeltaResourceSetDeserializer` | Delta feed | `DeltaResourceSet` |
| `ODataPrimitiveDeserializer` | Primitive values | `Value` |
| `ODataEnumDeserializer` | Enum values | `Value` |
| `ODataCollectionDeserializer` | Collection of primitives/enums | `Collection` |
| `ODataActionPayloadDeserializer` | Action parameters | `Parameter` |
| `ODataEntityReferenceLinkDeserializer` | `$ref` link | `EntityReferenceLink` |

### Customizing `ODataResourceDeserializer`

```csharp
public class MyResourceDeserializer : ODataResourceDeserializer
{
    public MyResourceDeserializer(IODataDeserializerProvider deserializerProvider)
        : base(deserializerProvider)
    { }

    // Override to intercept after all properties have been applied
    public override async Task ApplyStructuralPropertiesAsync(
        object resource, ODataResourceWrapper resourceWrapper,
        IEdmStructuredTypeReference structuredType, ODataDeserializerContext readContext)
    {
        await base.ApplyStructuralPropertiesAsync(resource, resourceWrapper, structuredType, readContext);
        // post-processing
    }

    // Override to skip a property or apply custom mapping
    public override void ApplyStructuralProperty(
        object resource, ODataProperty structuralProperty,
        IEdmStructuredTypeReference structuredType, ODataDeserializerContext readContext)
    {
        if (structuralProperty.Name == "SomeIgnored") return;
        base.ApplyStructuralProperty(resource, structuralProperty, structuredType, readContext);
    }
}
```

### Customizing `IODataDeserializerProvider`

```csharp
public class MyDeserializerProvider : ODataDeserializerProvider
{
    public MyDeserializerProvider(IServiceProvider serviceProvider)
        : base(serviceProvider)
    { }

    public override IODataEdmTypeDeserializer GetEdmTypeDeserializer(IEdmTypeReference edmType, bool isDelta = false)
    {
        if (edmType.IsEntity())
            return serviceProvider.GetRequiredService<MyResourceDeserializer>();
        return base.GetEdmTypeDeserializer(edmType, isDelta);
    }
}
```

Register per route:

```csharp
opt.AddRouteComponents("v1", model, svcs =>
{
    svcs.AddSingleton<IODataDeserializerProvider, MyDeserializerProvider>();
    svcs.AddSingleton<MyResourceDeserializer>();
});
```

---

## Delta (Partial Updates — PATCH)

`Delta<T>` is the deserialized body for PATCH requests. It tracks exactly which properties were sent in the payload.

```csharp
// Controller action
[HttpPatch]
public IActionResult Patch(int key, Delta<Product> delta)
{
    var product = _db.Products.Find(key);
    if (product == null) return NotFound();

    // Apply only changed properties
    delta.Patch(product);
    // Or replace all properties (PUT semantics)
    // delta.Put(product);

    _db.SaveChanges();
    return Updated(product);
}
```

`Delta<T>` API:
- `delta.GetChangedPropertyNames()` — list of properties present in the payload
- `delta.TryGetPropertyValue(name, out value)` — read a specific property
- `delta.TrySetPropertyValue(name, value)` — set a property
- `delta.Patch(existing)` — apply changed properties to an existing object
- `delta.Put(existing)` — copy all properties (including nulls) to existing object
- `delta.GetInstance()` — get the underlying T instance

For collections of changes (bulk operations), use `DeltaSet<T>`.

---

## Newtonsoft.Json Integration

Install the separate package:
```
Microsoft.AspNetCore.OData.NewtonsoftJson
```

Register in DI:
```csharp
services.AddControllers()
    .AddOData(opt => opt.AddRouteComponents("odata", model))
    .AddODataNewtonsoftJson();
```

This replaces the default `System.Text.Json` serializers with Newtonsoft.Json-based ones. Use when you need:
- `JsonConverter` attributes from Newtonsoft
- Features not yet in `System.Text.Json`

---

## ODataSerializerContext

Carries context through the serialization pipeline. Key properties:

| Property | Type | Description |
|---|---|---|
| `Model` | `IEdmModel` | The EDM model |
| `Path` | `ODataPath` | Current OData path |
| `NavigationSource` | `IEdmNavigationSource` | Entity set or singleton |
| `SelectExpandClause` | `SelectExpandClause` | Current $select/$expand |
| `Request` | `HttpRequest` | The HTTP request |
| `IsDelta` | `bool` | Whether this is delta serialization |
| `RootContext` | `ODataSerializerContext` | Root context for nested serialization |

Access in custom serializers via the `writeContext` parameter.

---

## ODataDeserializerContext

| Property | Type | Description |
|---|---|---|
| `Model` | `IEdmModel` | EDM model |
| `Path` | `ODataPath` | Current OData path |
| `ResourceType` | `Type` | CLR type being deserialized |
| `Request` | `HttpRequest` | The HTTP request |
| `IsDelta` | `bool` | Whether this is a delta payload |

---

## ResourceContext

`ResourceContext` is passed to serializer methods and gives access to the entity being serialized:

```csharp
public override ODataResource CreateResource(SelectExpandNode selectExpandNode, ResourceContext resourceContext)
{
    // Get the CLR object
    var product = resourceContext.ResourceInstance as Product;

    // Get service from DI (per-route scope)
    var myService = resourceContext.Request.GetRouteServices().GetService<IMyService>();

    return base.CreateResource(selectExpandNode, resourceContext);
}
```

---

## Custom Type Mapper (IODataTypeMapper)

When CLR types don't map 1:1 with EDM types, implement `IODataTypeMapper`:

```csharp
public class MyTypeMapper : DefaultODataTypeMapper
{
    public override IEdmTypeReference GetEdmTypeReference(IEdmModel edmModel, Type clrType, bool nullable)
    {
        // custom mapping
        if (clrType == typeof(MySpecialType))
            return edmModel.FindDeclaredType("MyNs.MyEdmType") as IEdmTypeReference;
        return base.GetEdmTypeReference(edmModel, clrType, nullable);
    }
}

// Register globally (not per-route)
services.AddSingleton<IODataTypeMapper, MyTypeMapper>();
```

---

## Common Pitfalls

- **Don't inject per-route services globally**: Services registered in `AddRouteComponents` are scoped to that route. Global registration goes via `services.AddSingleton<>()`.
- **Always call `base.*` in overrides** unless you intentionally replace behavior.
- **`ODataResourceSerializer` is async**: all virtual write methods return `Task` — use `await` correctly.
- **Delta<T> with inheritance**: pass the concrete type as `structuralType` parameter: `new Delta<Base>(typeof(Derived))`.
- **Avoid `[FromBody]` on OData actions** — use `ODataActionParameters` or direct model binding through OData formatter.
