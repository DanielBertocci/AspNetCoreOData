# Controllers and Minimal API in Microsoft.AspNetCore.OData

## ODataController (MVC Controllers)

### Setup

```csharp
// Program.cs / Startup.cs
services.AddControllers()
    .AddOData(opt =>
    {
        opt.Count().Filter().Expand().Select().OrderBy().SetMaxTop(100)
           .AddRouteComponents("odata", GetEdmModel());
    });
```

### ODataController Base Class

Derive from `ODataController` (which extends `ControllerBase`) to get OData-specific helper methods and automatic OData routing.

```csharp
using Microsoft.AspNetCore.OData.Routing.Controllers;
using Microsoft.AspNetCore.OData.Query;
using Microsoft.AspNetCore.OData.Deltas;

public class ProductsController : ODataController
{
    private readonly AppDbContext _db;

    public ProductsController(AppDbContext db) => _db = db;

    // GET /odata/Products
    // GET /odata/Products?$filter=Price gt 10&$orderby=Name&$top=5&$select=Id,Name
    [EnableQuery]
    public IQueryable<Product> Get() => _db.Products;

    // GET /odata/Products(1)
    [EnableQuery]
    public SingleResult<Product> Get([FromRoute] int key)
        => SingleResult.Create(_db.Products.Where(p => p.Id == key));

    // POST /odata/Products
    public async Task<IActionResult> Post([FromBody] Product product)
    {
        _db.Products.Add(product);
        await _db.SaveChangesAsync();
        return Created(product);  // ODataController.Created() sets Location header
    }

    // PUT /odata/Products(1)
    public async Task<IActionResult> Put([FromRoute] int key, [FromBody] Delta<Product> delta)
    {
        var product = await _db.Products.FindAsync(key);
        if (product == null) return NotFound();
        delta.Put(product);  // replaces all properties
        await _db.SaveChangesAsync();
        return Updated(product); // ODataController.Updated()
    }

    // PATCH /odata/Products(1)
    public async Task<IActionResult> Patch([FromRoute] int key, [FromBody] Delta<Product> delta)
    {
        var product = await _db.Products.FindAsync(key);
        if (product == null) return NotFound();
        delta.Patch(product);  // applies only changed properties
        await _db.SaveChangesAsync();
        return Updated(product);
    }

    // DELETE /odata/Products(1)
    public async Task<IActionResult> Delete([FromRoute] int key)
    {
        var product = await _db.Products.FindAsync(key);
        if (product == null) return NotFound();
        _db.Products.Remove(product);
        await _db.SaveChangesAsync();
        return NoContent();
    }
}
```

### ODataController Helper Methods

| Method | HTTP Status | Description |
|---|---|---|
| `Created(entity)` | 201 Created | Sets `Location` header from entity's edit link |
| `Updated(entity)` | 200/204 based on Prefer header | Handles `return=minimal` |
| `BadRequest(message)` | 400 | OData-formatted error |
| `BadRequest(ODataError)` | 400 | Structured OData error |
| `NotFound(message)` | 404 | OData-formatted error |
| `NotFound(ODataError)` | 404 | Structured OData error |
| `Unauthorized(message)` | 401 | OData-formatted error |
| `Conflict(message)` | 409 | OData-formatted error |
| `UnprocessableEntity(ODataError)` | 422 | OData-formatted error |

### Result Types

| Type | Use case |
|---|---|
| `SingleResult<T>` | Single entity query — combine with `[EnableQuery]` |
| `PageResult<T>` | Manual paging with next link and count |
| `CreatedODataResult<T>` | POST result with Location header |
| `UpdatedODataResult<T>` | PUT/PATCH result respecting Prefer header |

```csharp
// PageResult example (server-driven paging without EnableQuery)
public PageResult<Product> Get(ODataQueryOptions<Product> options)
{
    IQueryable<Product> query = _db.Products;
    query = (IQueryable<Product>)options.ApplyTo(query);
    var nextLink = Request.GetNextPageLink(pageSize: 10);
    return new PageResult<Product>(query.ToList(), nextLink, _db.Products.Count());
}
```

---

## Composite Keys

For entities with composite keys, the route template uses `{key1},{key2}` or `{firstName}={firstName},{lastName}={lastName}`.

```csharp
// Model
builder.EntitySet<Person>("People")
       .EntityType.HasKey(p => new { p.FirstName, p.LastName });

// Controller
public IActionResult Get([FromRoute] string keyFirstName, [FromRoute] string keyLastName)
{
    // key parameters follow pattern: key{PropertyName}
    var person = _db.People.Find(keyFirstName, keyLastName);
    return Ok(person);
}
```

---

## Navigation Property Actions

```csharp
// GET /odata/Orders(1)/Items
[EnableQuery]
public IQueryable<OrderItem> GetItems([FromRoute] int key)
    => _db.OrderItems.Where(i => i.OrderId == key);

// POST /odata/Orders(1)/Items
public async Task<IActionResult> PostToItems([FromRoute] int key, [FromBody] OrderItem item)
{
    item.OrderId = key;
    _db.OrderItems.Add(item);
    await _db.SaveChangesAsync();
    return Created(item);
}

// GET /odata/Orders(1)/Items(5)
[EnableQuery]
public SingleResult<OrderItem> GetItemsFromOrder([FromRoute] int key, [FromRoute] int relatedKey)
    => SingleResult.Create(_db.OrderItems.Where(i => i.OrderId == key && i.Id == relatedKey));

// DELETE /odata/Orders(1)/Items/$ref?$id=http://.../Items(5)
public async Task<IActionResult> DeleteRefToItems([FromRoute] int key, [FromRoute] int relatedKey)
{
    // handle $ref DELETE
}
```

---

## Bound Functions and Actions

```csharp
// Model builder:
// builder.EntityType<Product>().Collection.Function("GetBySku").ReturnsFromEntitySet<Product>("Products");
//   .Parameter<string>("sku");

// GET /odata/Products/GetBySku(sku='ABC123')
[HttpGet]
public IActionResult GetBySku(string sku)
{
    var product = _db.Products.FirstOrDefault(p => p.Sku == sku);
    return product == null ? NotFound() : Ok(product);
}

// Model builder:
// builder.EntityType<Product>().Action("MarkAsSold");
//   .Parameter<int>("quantity");

// POST /odata/Products(1)/MarkAsSold
[HttpPost]
public IActionResult MarkAsSold([FromRoute] int key, ODataActionParameters parameters)
{
    int quantity = (int)parameters["quantity"];
    // ...
    return Ok();
}
```

### Action Parameters

For bound/unbound actions, the body is deserialized into `ODataActionParameters` (a `Dictionary<string, object>`):

```csharp
[HttpPost]
public IActionResult BoundAction([FromRoute] int key, ODataActionParameters parameters)
{
    int p1 = (int)parameters["p1"];
    Address p2 = parameters["p2"] as Address;
    IEnumerable<string> p3 = parameters["p3"] as IEnumerable<string>;
    return Ok();
}
```

For untyped/dynamic action parameters, use `ODataUntypedActionParameters`.

---

## Attribute Routing vs Convention Routing

### Convention Routing (default)

Controller method names determine the routes automatically:

| Method name pattern | Mapped route |
|---|---|
| `Get()` | `GET /{entityset}` |
| `Get(key)` | `GET /{entityset}({key})` |
| `Post()` | `POST /{entityset}` |
| `Put(key)` | `PUT /{entityset}({key})` |
| `Patch(key)` | `PATCH /{entityset}({key})` |
| `Delete(key)` | `DELETE /{entityset}({key})` |
| `GetNavProp(key)` | `GET /{entityset}({key})/NavProp` |
| `PostNavProp(key)` | `POST /{entityset}({key})/NavProp` |
| `GetFromDerivedType()` | `GET /{entityset}/Ns.DerivedType` |
| `FunctionName(params)` | `GET /{entityset}/Ns.FunctionName(params)` |
| `FunctionName(key, params)` | `GET /{entityset}({key})/Ns.FunctionName(params)` |

### Attribute Routing (explicit)

For fine-grained control, use `[HttpGet]`, `[HttpPost]` etc. with OData-aware templates:

```csharp
[ODataAttributeRouting]  // not needed if controller derives from ODataController
public class ProductsController : ControllerBase
{
    [HttpGet("odata/Products")]
    [EnableQuery]
    public IQueryable<Product> GetProducts() => _db.Products;

    [HttpGet("odata/Products({key})")]
    public SingleResult<Product> GetProduct(int key)
        => SingleResult.Create(_db.Products.Where(p => p.Id == key));
}
```

### Mixed Routing

To use OData routing on some actions and standard ASP.NET Core routing on others in the same controller:

```csharp
public class ProductsController : ODataController  // enables OData routing
{
    // OData convention routing
    [EnableQuery]
    public IQueryable<Product> Get() => _db.Products;

    // Opt-out of OData routing for this action
    [ODataIgnored]
    [HttpGet("api/products/legacy")]
    public IActionResult GetLegacy() => Ok("legacy");
}
```

### Multi-Route Controllers

When multiple route components are registered:

```csharp
// Apply to a specific route prefix
[ODataRouteComponent("v1")]
public class V1ProductsController : ODataController { ... }

// Apply to default (empty prefix) route
[ODataRouteComponent]
public class ProductsController : ODataController { ... }
```

---

## $ref (Reference Links) Endpoints

```csharp
// GET /odata/Orders(1)/Customer/$ref
[HttpGet]
public IActionResult GetRefToCustomer([FromRoute] int key)
{
    var link = Url.CreateODataLink("odata", Request.ODataFeature().Path);
    return Ok(new Uri(link));
}

// PUT /odata/Orders(1)/Customer/$ref
[HttpPut]
public async Task<IActionResult> CreateRefToCustomer([FromRoute] int key, [FromBody] Uri link)
{
    var relatedKey = Request.GetKeyFromLinkUri<int>(link, Request.ODataFeature().Model);
    // ...
    return NoContent();
}

// DELETE /odata/Orders(1)/Customer/$ref
[HttpDelete]
public async Task<IActionResult> DeleteRefToCustomer([FromRoute] int key)
{
    // ...
    return NoContent();
}
```

---

## Minimal API (OData Mini)

### Setup

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddOData(opt => opt.EnableAll());
// or fine-grained:
// builder.Services.AddOData(opt => opt.Count().Filter().Expand().Select().OrderBy());

var app = builder.Build();
```

`AddOData(Action<ODataMiniOptions>)` is the Minimal API variant. It does NOT require `AddControllers()`.

### Basic Endpoints

```csharp
// Simple IQueryable response with OData query support
app.MapGet("/products", (AppDb db) => db.Products)
   .WithODataResult()
   .AddODataQueryEndpointFilter();

// With validation settings
app.MapGet("/products", (AppDb db) => db.Products)
   .WithODataResult()
   .AddODataQueryEndpointFilter(
       validationSetup: v => { v.MaxTop = 100; v.AllowedQueryOptions = AllowedQueryOptions.Filter | AllowedQueryOptions.OrderBy; },
       querySetup: q => { q.PageSize = 20; });
```

### Manual Query Application

```csharp
app.MapGet("/products", (AppDb db, ODataQueryOptions<Product> options) =>
{
    IQueryable query = options.ApplyTo(db.Products);
    return query;
}).WithODataResult();
```

### Service Document and Metadata

```csharp
IEdmModel model = BuildEdmModel();

// Service document: GET /odata
app.MapODataServiceDocument("odata", model);

// $metadata: GET /odata/$metadata
app.MapODataMetadata("odata/$metadata", model);
```

### Mini Batch

```csharp
// Must be called early (before MapGet/MapPost calls)
app.UseODataMiniBatching("odata/$batch", model);
```

### OData Filtering with Custom Binder (Minimal API)

```csharp
builder.Services.AddOData(opt => opt.EnableAll());

// Override the filter binder per-request if needed:
var metadata = new ODataMiniMetadata();
metadata.Services = services =>
{
    services.AddSingleton<IFilterBinder, MyCustomFilterBinder>();
};
```

### ODataMiniOptions vs ODataOptions

| | `ODataMiniOptions` | `ODataOptions` |
|---|---|---|
| Used with | `AddOData(Action<ODataMiniOptions>)` (Minimal API) | `AddOData(Action<ODataOptions>)` (MVC) |
| Route components | No — model passed directly to endpoint | Yes — `AddRouteComponents()` |
| Routing conventions | No | Yes |
| `EnableAll()` | Yes | `Count().Filter().Expand().Select().OrderBy()` |

---

## EnableQuery Attribute

`[EnableQuery]` is an `ActionFilterAttribute` that applies OData query options to the action result.

```csharp
[EnableQuery(
    MaxTop = 100,
    MaxExpansionDepth = 3,
    AllowedQueryOptions = AllowedQueryOptions.Filter | AllowedQueryOptions.OrderBy | AllowedQueryOptions.Top,
    AllowedFunctions = AllowedFunctions.AllStringFunctions,
    PageSize = 20,           // server-driven paging
    EnsureStableOrdering = true)]
public IQueryable<Product> Get() => _db.Products;
```

`[EnableQuery]` can also be placed on the controller class to apply to all actions.

Key properties:

| Property | Default | Description |
|---|---|---|
| `MaxTop` | null (unlimited) | Maximum value of `$top` |
| `MaxExpansionDepth` | 2 | Maximum `$expand` depth |
| `PageSize` | null | Server-driven page size |
| `AllowedQueryOptions` | `Supported` | Bit-flag of allowed query options |
| `AllowedFunctions` | `AllFunctions` | Functions allowed in `$filter` |
| `AllowedOrderByProperties` | all | Comma-separated list |
| `AllowedArithmeticOperators` | `All` | Operators in `$filter` |
| `AllowedLogicalOperators` | `All` | Operators in `$filter` |
| `EnsureStableOrdering` | `true` | Adds a secondary key sort |

### Manual Query Application

When you need full control over query application:

```csharp
public IActionResult Get(ODataQueryOptions<Product> options)
{
    var settings = new ODataQuerySettings { PageSize = 10 };
    IQueryable result = options.ApplyTo(_db.Products, settings);
    return Ok(result);
}
```

`ODataQueryOptions<T>` can be injected directly (without `[EnableQuery]`) and applied manually.

---

## Request Helpers (HttpRequest Extensions)

```csharp
// Access OData feature info
IODataFeature feature = Request.ODataFeature();
IEdmModel model = Request.GetModel();
ODataPath path = feature.Path;
string routePrefix = feature.RoutePrefix;

// Access per-route services
IServiceProvider routeServices = Request.GetRouteServices();

// Get OData options
ODataOptions options = Request.ODataOptions();

// Create next page link for server-driven paging
Uri nextLink = Request.GetNextPageLink(pageSize: 10, instance: result, objClrType: typeof(Product));
```
