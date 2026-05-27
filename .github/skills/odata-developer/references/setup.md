# Setup and Registration in Microsoft.AspNetCore.OData

## Packages

| Package | Purpose |
|---|---|
| `Microsoft.AspNetCore.OData` | Core library — MVC controllers, OData formatters, routing |
| `Microsoft.OData.ModelBuilder` | `ODataConventionModelBuilder`, `ODataModelBuilder` (transitive dep) |
| `Microsoft.AspNetCore.OData.NewtonsoftJson` | Newtonsoft.Json serializer replacement |

---

## MVC Controller Setup (Modern — .NET 6+)

```csharp
// Program.cs
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddControllers()
    .AddOData(opt =>
    {
        // Enable query capabilities globally
        opt.Count()
           .Filter()
           .Expand()
           .Select()
           .OrderBy()
           .SetMaxTop(100);

        // Register route components (one per API version/route prefix)
        opt.AddRouteComponents(BuildEdmModel());          // default: no prefix
        opt.AddRouteComponents("v1", BuildEdmModelV1()); // prefix: /v1
        opt.AddRouteComponents("v2", BuildEdmModelV2(), svcs =>
        {
            // Override built-in services for this route
            svcs.AddSingleton<IODataSerializerProvider, MySerializerProvider>();
            svcs.AddSingleton<ODataBatchHandler, DefaultODataBatchHandler>();
        });
    });

var app = builder.Build();

// Order matters for OData middleware
app.UseODataRouteDebug();      // optional: /$odata debug endpoint
app.UseODataQueryRequest();    // optional: POST /$query support
app.UseODataBatching();        // required for $batch support (before UseRouting)
app.UseRouting();
app.MapControllers();

app.Run();
```

## Legacy Setup (pre-.NET 6 / Startup.cs)

```csharp
public void ConfigureServices(IServiceCollection services)
{
    services.AddControllers()
        .AddOData(opt => opt
            .Count().Filter().Expand().Select().OrderBy().SetMaxTop(100)
            .AddRouteComponents("odata", GetEdmModel()));
}

public void Configure(IApplicationBuilder app)
{
    app.UseODataBatching();
    app.UseRouting();
    app.UseEndpoints(e => e.MapControllers());
}
```

> **Do NOT** use `app.UseMvc()` or the old `config.Routes.MapODataServiceRoute()` patterns — these are from OData WebApi and are not supported.

---

## Minimal API Setup

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddOData(opt =>
{
    // ODataMiniOptions — no route components
    opt.Count().Filter().Expand().Select().OrderBy();
    // or simply:
    // opt.EnableAll();
});

// Optional: customize HTTP JSON for wrapper types
builder.Services.ConfigureHttpJsonOptions(options =>
{
    options.SerializerOptions.WriteIndented = true;
});

var app = builder.Build();

// Batch support (call early)
app.UseODataMiniBatching("odata/$batch", model);

// Map endpoints
app.MapGet("/odata/Products", (AppDb db) => db.Products)
   .WithODataResult()
   .AddODataQueryEndpointFilter();

app.MapODataServiceDocument("odata", model);
app.MapODataMetadata("odata/$metadata", model);

app.Run();
```

---

## ODataOptions Reference

| Property | Default | Description |
|---|---|---|
| `UrlKeyDelimiter` | `Slash` | `Parentheses` = `/Products(1)`, `Slash` = `/Products/1` |
| `EnableContinueOnErrorHeader` | `false` | `odata.continue-on-error` preference in batch |
| `EnableAttributeRouting` | `true` | Enable attribute-based OData routing |
| `TimeZone` | `TimeZoneInfo.Local` | DateTime serialization timezone |
| `Conventions` | built-in list | List of `IODataControllerActionConvention` |
| `RouteOptions` | defaults | `ODataRouteOptions` fine-tuning |
| `RouteComponents` | empty | Dictionary of prefix → (EdmModel, ServiceProvider) |

### Fluent Query Configuration

```csharp
opt.Count();            // enable $count
opt.Filter();           // enable $filter
opt.Expand();           // enable $expand
opt.Select();           // enable $select
opt.OrderBy();          // enable $orderby
opt.SetMaxTop(100);     // set max $top value
// or all at once:
opt.EnableAll();        // enables Count, Filter, Expand, Select, OrderBy (no MaxTop)
```

---

## ODataMiniOptions Reference (Minimal API)

| Property | Default | Description |
|---|---|---|
| `EnableAll()` | — | Enables all query options |
| `Count()` / `Filter()` / etc. | — | Enable individual options |
| `MaxReceivedMessageSize` | `1048576` (1 MB) | Max batch request body size |

---

## ODataRouteOptions Reference

```csharp
opt.RouteOptions.EnableKeyAsSegment = false;
opt.RouteOptions.EnableQualifiedOperationCall = true;
opt.RouteOptions.EnableUnqualifiedOperationCall = true;
opt.RouteOptions.EnableNonParenthesisForEmptyParameterFunction = false;
opt.RouteOptions.EnablePropertyNameCaseInsensitive = false;
opt.RouteOptions.EnableActionNameCaseInsensitive = false;
opt.RouteOptions.EnableKeyInParenthesis = true;
opt.RouteOptions.EnableControllerNameCaseInsensitive = false;
```

---

## Per-Route Service Overrides

The following services can be replaced per route component:

| Interface | Default Implementation | Purpose |
|---|---|---|
| `IODataSerializerProvider` | `ODataSerializerProvider` | Selects serializer by type |
| `IODataDeserializerProvider` | `ODataDeserializerProvider` | Selects deserializer by type |
| `ODataResourceSerializer` | built-in | Serializes entity/complex types |
| `ODataResourceSetSerializer` | built-in | Serializes collections |
| `ODataResourceDeserializer` | built-in | Deserializes entity/complex types |
| `ODataBatchHandler` | `DefaultODataBatchHandler` | Handles $batch requests |
| `IETagHandler` | `DefaultODataETagHandler` | ETag generation |
| `IODataTypeMapper` | `DefaultODataTypeMapper` | CLR ↔ EDM type mapping |

Register in the per-route `configureServices` action:

```csharp
opt.AddRouteComponents("v1", model, services =>
{
    services.AddSingleton<IODataSerializerProvider, MySerializerProvider>();
    services.AddSingleton<ODataBatchHandler, MyBatchHandler>();
});
```

---

## Customizing HTTP JSON (Minimal API Wrappers)

When using Minimal API OData, the following JSON converters are auto-registered to handle OData wrapper types:

- `SelectExpandWrapperConverter`
- `PageResultValueConverter`
- `DynamicTypeWrapperConverter`
- `SingleResultValueConverter`

These are added by `AddOData(Action<ODataMiniOptions>)`. If you call `ConfigureHttpJsonOptions` yourself, do not remove these converters.

---

## Common Registration Mistakes

| Mistake | Correct approach |
|---|---|
| `services.AddOData()` without `AddControllers()` for MVC | Use `services.AddControllers().AddOData(...)` |
| Calling `services.AddOData(Action<ODataMiniOptions>)` with MVC controllers | Use `IMvcBuilder.AddOData(Action<ODataOptions>)` |
| Registering global serializer overrides instead of per-route | Use the `configureServices` param in `AddRouteComponents` |
| Forgetting `app.UseODataBatching()` before `app.UseRouting()` | Batch middleware must precede routing |
| Using `ODataOptions.AddRouteComponents` after application start | Must be done in `ConfigureServices`/`AddOData` |
