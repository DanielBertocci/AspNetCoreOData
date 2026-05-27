# Testing Microsoft.AspNetCore.OData Applications

## Testing Approaches

| Approach | Isolation | Speed | Use when |
|---|---|---|---|
| Unit tests | High | Fastest | Testing serializers, deserializers, conventions, query binders in isolation |
| Integration tests (WebApplicationFactory) | Medium | Fast | Testing full request pipeline without network |
| E2E tests (real HTTP) | Low | Slower | Testing complete flows including network stack |

---

## Unit Testing

### Testing Serializers

```csharp
using Microsoft.AspNetCore.OData.Formatter.Serialization;
using Microsoft.AspNetCore.OData.Tests.Commons; // ODataFormatterHelpers

public class MyResourceSerializerTests
{
    [Fact]
    public async Task CreateResource_AddsCustomProperty()
    {
        // Arrange
        IEdmModel model = BuildModel();
        var serializerProvider = ODataFormatterHelpers.GetSerializerProvider();
        var serializer = new MyResourceSerializer(serializerProvider);

        var product = new Product { Id = 1, Name = "Test" };
        var resourceContext = ODataFormatterHelpers.CreateResourceContext(model, product);

        // Act
        var resource = serializer.CreateResource(
            new SelectExpandNode(), resourceContext);

        // Assert
        Assert.Contains(resource.Properties, p => p.Name == "ComputedField");
    }
}
```

### Testing Deserializers

```csharp
public class MyResourceDeserializerTests
{
    [Fact]
    public async Task ReadAsync_AppliesCustomMapping()
    {
        // Arrange
        IEdmModel model = BuildModel();
        var deserializerProvider = ODataFormatterHelpers.GetDeserializerProvider();
        var deserializer = new MyResourceDeserializer(deserializerProvider);

        string json = @"{ ""Id"": 1, ""Name"": ""Test"" }";
        var request = RequestFactory.Create(HttpMethod.Post, "http://localhost/Products", model);
        // ... set up readContext

        // Act
        var result = await deserializer.ReadAsync(...);

        // Assert
        var product = Assert.IsType<Product>(result);
        Assert.Equal(1, product.Id);
    }
}
```

### Testing Routing Conventions

```csharp
public class MyConventionTests
{
    [Fact]
    public void AppliesToAction_ExportAction_ReturnsTrue()
    {
        // Arrange
        IEdmModel model = BuildModel();
        var convention = new ExportRoutingConvention();

        var controllerModel = ControllerModelHelpers.BuildControllerModel<ProductsController>("Export");
        var actionModel = controllerModel.Actions.First();
        var entitySet = model.FindDeclaredNavigationSource("Products") as IEdmEntitySet;

        var context = new ODataControllerActionContext(
            prefix: "odata",
            model: model,
            controller: controllerModel)
        {
            EntitySet = entitySet,
            Action = actionModel
        };

        // Act
        bool result = convention.AppliesToAction(context);

        // Assert
        Assert.True(result);
    }
}
```

### Testing ODataQueryOptions

```csharp
public class QueryOptionsTests
{
    [Fact]
    public void ApplyTo_FilterByPrice_ReturnsFiltered()
    {
        // Arrange
        IEdmModel model = BuildModel();
        var request = RequestFactory.Create(
            HttpMethod.Get,
            "http://localhost/Products?$filter=Price gt 10",
            model);

        var queryContext = new ODataQueryContext(model, typeof(Product), new ODataPath());
        var options = new ODataQueryOptions<Product>(queryContext, request);

        var data = new List<Product>
        {
            new Product { Id = 1, Price = 5 },
            new Product { Id = 2, Price = 15 },
        }.AsQueryable();

        // Act
        var result = options.ApplyTo(data) as IQueryable<Product>;

        // Assert
        var list = result.ToList();
        Assert.Single(list);
        Assert.Equal(2, list[0].Id);
    }
}
```

### Testing EnableQueryAttribute

```csharp
public class EnableQueryAttributeTests
{
    [Fact]
    public async Task OnActionExecuted_LimitsResults()
    {
        // Arrange
        var attribute = new EnableQueryAttribute { PageSize = 2, MaxTop = 10 };
        IEdmModel model = BuildModel();

        var products = new List<Product> { ... }.AsQueryable();

        var actionContext = new ActionExecutedContext(
            new ActionContext(
                RequestFactory.Create(HttpMethod.Get, "http://localhost/Products"),
                new RouteData(),
                new ActionDescriptor()),
            new List<IFilterMetadata>(),
            controller: null)
        {
            Result = new ObjectResult(products)
        };

        // Act
        attribute.OnActionExecuted(actionContext);

        // Assert
        var result = Assert.IsType<ObjectResult>(actionContext.Result);
        var paged = Assert.IsAssignableFrom<IEnumerable<Product>>(result.Value);
        Assert.Equal(2, paged.Count());
    }
}
```

---

## Integration Testing with WebApplicationFactory

### Setup Pattern

```csharp
public class ProductsIntegrationTests : IClassFixture<WebApplicationFactory<Program>>
{
    private readonly HttpClient _client;

    public ProductsIntegrationTests(WebApplicationFactory<Program> factory)
    {
        _client = factory.WithWebHostBuilder(builder =>
        {
            builder.ConfigureServices(services =>
            {
                // Replace DB with in-memory
                services.RemoveAll<DbContextOptions<AppDbContext>>();
                services.AddDbContext<AppDbContext>(opt =>
                    opt.UseInMemoryDatabase(Guid.NewGuid().ToString()));
            });
        }).CreateClient();
    }

    [Fact]
    public async Task Get_Products_ReturnsODataCollection()
    {
        // Act
        var response = await _client.GetAsync("/odata/Products");

        // Assert
        response.EnsureSuccessStatusCode();
        var content = await response.Content.ReadAsStringAsync();
        var result = JsonDocument.Parse(content);
        Assert.True(result.RootElement.TryGetProperty("value", out _));
    }

    [Fact]
    public async Task Get_Products_Filter_ReturnsFiltered()
    {
        var response = await _client.GetAsync("/odata/Products?$filter=Price gt 10");
        response.EnsureSuccessStatusCode();
        var content = await response.Content.ReadAsStringAsync();
        // parse and assert
    }

    [Fact]
    public async Task Post_Product_Returns201WithLocation()
    {
        var payload = new StringContent(
            """{"Name": "Widget", "Price": 9.99}""",
            Encoding.UTF8,
            "application/json");

        var response = await _client.PostAsync("/odata/Products", payload);

        Assert.Equal(HttpStatusCode.Created, response.StatusCode);
        Assert.NotNull(response.Headers.Location);
    }

    [Fact]
    public async Task Patch_Product_UpdatesOnlyChangedFields()
    {
        var payload = new StringContent(
            """{"Price": 19.99}""",
            Encoding.UTF8,
            "application/json");

        var response = await _client.PatchAsync("/odata/Products(1)", payload);
        Assert.Equal(HttpStatusCode.NoContent, response.StatusCode);
    }
}
```

---

## E2E Testing Pattern (WebHostTestFixture)

The repository uses a custom `WebHostTestFixture<T>` + `WebHostTestBase<T>` pattern for E2E tests that spin up a real Kestrel server. This pattern is for E2E tests only.

### Step 1: Create a test class that implements `UpdateConfigureServices`

```csharp
public class ProductsE2ETests : WebHostTestBase<ProductsE2ETests>
{
    public ProductsE2ETests(WebHostTestFixture<ProductsE2ETests> fixture)
        : base(fixture) { }

    // The fixture calls this via reflection
    internal static void UpdateConfigureServices(IServiceCollection services)
    {
        IEdmModel model = BuildModel();

        services.AddControllers()
            .AddOData(opt => opt
                .Count().Filter().Expand().Select().OrderBy().SetMaxTop(100)
                .AddRouteComponents("odata", model));
    }

    // The fixture calls this via reflection
    internal static void UpdateConfigure(IApplicationBuilder app)
    {
        app.UseRouting();
        app.UseEndpoints(endpoints => endpoints.MapControllers());
    }

    [Fact]
    public async Task Get_Products_ReturnsJson()
    {
        var response = await Client.GetAsync($"{BaseAddress}/odata/Products");
        response.EnsureSuccessStatusCode();
        var json = await response.Content.ReadAsStringAsync();
        Assert.Contains("\"value\"", json);
    }
}
```

> **Note**: The `UpdateConfigureServices` and `UpdateConfigure` methods are discovered via reflection by `WebHostTestFixture`. They must be `internal static`.

---

## Request Factory Helpers

Many unit tests use `RequestFactory` to create fake `HttpRequest` objects:

```csharp
// From test project utilities
HttpRequest request = RequestFactory.Create(
    method: HttpMethod.Get,
    uri: "http://localhost/odata/Products?$filter=Price gt 5",
    model: model,        // sets IODataFeature.Model
    routePrefix: "odata");

// Access OData feature
IODataFeature feature = request.ODataFeature();
IEdmModel m = request.GetModel();
```

---

## Testing $metadata Endpoint

```csharp
[Fact]
public async Task Get_Metadata_ReturnsValidCsdl()
{
    var response = await _client.GetAsync("/odata/$metadata");

    Assert.Equal(HttpStatusCode.OK, response.StatusCode);
    var content = await response.Content.ReadAsStringAsync();
    Assert.Contains("EntityType", content);
    Assert.Contains("Product", content);
}
```

---

## Testing OData Errors

```csharp
[Fact]
public async Task Get_InvalidFilter_ReturnsBadRequest()
{
    var response = await _client.GetAsync("/odata/Products?$filter=nonexistent eq 1");

    Assert.Equal(HttpStatusCode.BadRequest, response.StatusCode);
    var content = await response.Content.ReadAsStringAsync();
    var doc = JsonDocument.Parse(content);
    Assert.True(doc.RootElement.TryGetProperty("error", out _));
}
```

---

## Testing Delta (PATCH)

```csharp
[Fact]
public void Delta_Patch_OnlyUpdatesSpecifiedProperties()
{
    var original = new Product { Id = 1, Name = "Original", Price = 10.0m };
    var delta = new Delta<Product>();
    delta.TrySetPropertyValue("Price", 20.0m);

    delta.Patch(original);

    Assert.Equal("Original", original.Name); // unchanged
    Assert.Equal(20.0m, original.Price);     // changed
}

[Fact]
public void Delta_GetChangedPropertyNames_ReturnsCorrectSet()
{
    var delta = new Delta<Product>();
    delta.TrySetPropertyValue("Name", "New Name");

    var changed = delta.GetChangedPropertyNames().ToList();
    Assert.Single(changed);
    Assert.Contains("Name", changed);
}
```

---

## Testing Query Binders

For custom filter/orderby/selectexpand binders, test them directly:

```csharp
public class MyFilterBinderTests
{
    [Fact]
    public void Bind_CustomFunction_ProducesExpression()
    {
        IEdmModel model = BuildModel();
        var binder = new MyFilterBinder();

        var context = new QueryBinderContext(model, new ODataQuerySettings(), typeof(Product));
        // parse a filter clause
        var filterClause = ParseFilter("myfunction(Name) eq true", model, typeof(Product));

        // Act
        var expression = binder.BindFilter(filterClause, context);

        // Assert
        Assert.NotNull(expression);
    }
}
```

---

## Useful Test Utilities in the Repository

| Type | Location | Purpose |
|---|---|---|
| `WebHostTestFixture<T>` | `test/E2E.Tests/Commons` | Spins up real Kestrel server |
| `WebHostTestBase<T>` | `test/E2E.Tests/Commons` | Base class for E2E tests |
| `TestODataController` | `test/E2E.Tests/Commons` | Wraps result types for assertions |
| `ODataFormatterHelpers` | `test/Tests/Formatter` | Creates formatters/providers for unit tests |

---

## Best Practices

1. **Prefer `WebApplicationFactory`** over `WebHostTestFixture` for new tests — it integrates better with the .NET test host and avoids port conflicts.
2. **Use in-memory DB** for integration tests: `services.AddDbContext<AppDbContext>(o => o.UseInMemoryDatabase(Guid.NewGuid().ToString()))`.
3. **Don't test internal types** — only test via the public API surface.
4. **Test both happy paths and error paths** — especially OData validation errors (bad `$filter`, exceeding `MaxTop`, etc.).
5. **For serializer/deserializer unit tests**, construct objects from the public API (constructors and virtual methods only).
6. **Assert on OData response envelopes** — OData responses wrap values in `{"value": [...], "@odata.count": n}`.
7. **Set `Accept: application/json` header** in HTTP tests to ensure JSON response (not XML).
8. **Use `$format=json` query option** as an alternative to Accept header.
