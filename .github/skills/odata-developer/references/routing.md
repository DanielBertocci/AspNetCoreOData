# Routing Conventions in Microsoft.AspNetCore.OData

## Architecture

OData routing in MVC is handled by a two-phase pipeline:

1. **Build phase** (`IApplicationModelProvider`): `ODataRoutingApplicationModelProvider` iterates over all controllers and actions, applying conventions to generate route templates.
2. **Match phase** (`MatcherPolicy`): `ODataRoutingMatcherPolicy` selects the matching endpoint at request time based on the parsed OData path.

Conventions implement `IODataControllerActionConvention` and are registered in `ODataOptions.Conventions`. They run in ascending `Order` value.

---

## Built-in Conventions

| Convention | Order | Handles |
|---|---|---|
| `AttributeRoutingConvention` | -100 (runs first) | `[HttpGet]`, `[HttpPost]` etc. with OData templates |
| `MetadataRoutingConvention` | 0 | `$metadata` and service document |
| `EntitySetRoutingConvention` | 100 | EntitySet CRUD |
| `SingletonRoutingConvention` | 200 | Singleton CRUD |
| `EntityRoutingConvention` | 300 | Entity by key |
| `NavigationRoutingConvention` | 400 | Navigation properties |
| `RefRoutingConvention` | 500 | `$ref` endpoints |
| `PropertyRoutingConvention` | 600 | Structural properties |
| `FunctionRoutingConvention` | 700 | Bound OData functions |
| `ActionRoutingConvention` | 800 | Bound OData actions |
| `OperationImportRoutingConvention` | 900 | Unbound functions/actions (function/action imports) |
| `OperationRoutingConvention` | 1000 | Catch-all for remaining operations |

---

## IODataControllerActionConvention

```csharp
public interface IODataControllerActionConvention
{
    int Order { get; }

    // Called once per controller — return false to skip all actions in this controller
    bool AppliesToController(ODataControllerActionContext context);

    // Called once per action — return true to claim this action (stops further conventions)
    bool AppliesToAction(ODataControllerActionContext context);
}
```

### ODataControllerActionContext

Key properties available during convention processing:

| Property | Type | Description |
|---|---|---|
| `Controller` | `ControllerModel` | The controller being processed |
| `Action` | `ActionModel` | The action being processed |
| `EntitySet` | `IEdmEntitySet` | Matched entity set (if any) |
| `Singleton` | `IEdmSingleton` | Matched singleton (if any) |
| `Model` | `IEdmModel` | EDM model for this route |
| `Options` | `ODataOptions` | Global OData options |
| `Prefix` | `string` | Route prefix |

---

## Adding a Custom Convention

### Method 1: Via ODataOptions.Conventions

```csharp
services.AddControllers().AddOData(opt =>
{
    opt.AddRouteComponents("odata", model)
       .Conventions.Add(new MyConvention());
});
```

### Method 2: Fluent in AddOData

```csharp
services.AddControllers().AddOData(opt =>
    opt.AddRouteComponents("odata", model)
       .Conventions.Add(new MyConvention()));
```

### Method 3: Remove a built-in convention

```csharp
opt.Conventions.Remove(
    opt.Conventions.First(c => c is MetadataRoutingConvention));
```

---

## Writing a Custom Convention

Example: A convention that maps `GET /odata/{entityset}/Export` to any action named `Export`:

```csharp
public class ExportRoutingConvention : IODataControllerActionConvention
{
    public int Order => 1500; // runs after all built-ins

    public bool AppliesToController(ODataControllerActionContext context)
        => context.EntitySet != null; // only entity set controllers

    public bool AppliesToAction(ODataControllerActionContext context)
    {
        ActionModel action = context.Action;
        if (action.ActionName != "Export") return false;

        // Build the OData route template
        IEdmEntitySet entitySet = context.EntitySet;
        string template = $"{entitySet.Name}/Export";

        // Add an OData route selector
        ODataPathTemplate pathTemplate = new ODataPathTemplate(
            new EntitySetSegmentTemplate(entitySet),
            new CustomExportSegmentTemplate());

        action.AddSelector("get", context.Prefix, context.Model, pathTemplate);
        return true; // claim the action
    }
}
```

> **Tip**: Use existing `*SegmentTemplate` classes from `Microsoft.AspNetCore.OData.Routing.Template` as building blocks.

---

## Attribute Routing (OData-aware)

Attribute routing lets you write explicit OData URL templates on action methods. The `AttributeRoutingConvention` (Order = -100) processes these.

```csharp
// Option A: Controller derives from ODataController (has [ODataAttributeRouting] implicitly)
public class ProductsController : ODataController
{
    [HttpGet("odata/Products")]
    [EnableQuery]
    public IQueryable<Product> Get() => ...;

    [HttpGet("odata/Products({key})")]
    public SingleResult<Product> Get(int key) => ...;

    // Unbound function via attribute route
    [HttpGet("odata/CalculateTax(amount={amount})")]
    public decimal CalculateTax(decimal amount) => ...;
}

// Option B: Regular controller opted into OData routing
[ODataAttributeRouting]
public class SpecialController : ControllerBase
{
    [HttpGet("odata/Products/Special.GetTop")]
    public IActionResult GetTopProducts() => ...;
}

// Opt a single action OUT of OData routing
public class MixedController : ODataController
{
    [ODataIgnored]
    [HttpGet("api/health")]
    public IActionResult Health() => Ok("healthy");
}
```

---

## ODataRouteOptions

Configure URL key formatting via `ODataOptions.RouteOptions`:

```csharp
services.AddControllers().AddOData(opt =>
{
    opt.RouteOptions.EnableKeyAsSegment = false;          // /Products(1) not /Products/1
    opt.RouteOptions.EnableQualifiedOperationCall = true; // Ns.FunctionName vs FunctionName
    opt.RouteOptions.EnableUnqualifiedOperationCall = true;
    opt.RouteOptions.EnableNonParenthesisForEmptyParameterFunction = false;
    opt.RouteOptions.EnablePropertyNameCaseInsensitive = false;
    opt.RouteOptions.EnableActionNameCaseInsensitive = false;
});
```

---

## URL Key Delimiter

```csharp
opt.UrlKeyDelimiter = ODataUrlKeyDelimiter.Parentheses; // /Products(1)  [default]
opt.UrlKeyDelimiter = ODataUrlKeyDelimiter.Slash;       // /Products/1
```

---

## Convention Routing — Method Name Mapping

The built-in conventions match controller method names following strict patterns. **Case-sensitive by default.**

### EntitySetRoutingConvention (GET collection, POST)

| Method name | Route |
|---|---|
| `Get()` or `GetProducts()` | `GET /Products` |
| `GetFromSpecialProduct()` or `GetProductsFromSpecialProduct()` | `GET /Products/Ns.SpecialProduct` |
| `Post()` or `PostProduct()` | `POST /Products` |
| `PostFromSpecialProduct()` | `POST /Products/Ns.SpecialProduct` |
| `Patch()` | `PATCH /Products` (delta set) |

### EntityRoutingConvention (GET/PUT/PATCH/DELETE single entity)

| Method name | Route |
|---|---|
| `Get(key)` | `GET /Products(1)` |
| `GetFromDerived(key)` | `GET /Products(1)/Ns.Derived` |
| `Put(key)` | `PUT /Products(1)` |
| `Patch(key)` | `PATCH /Products(1)` |
| `Delete(key)` | `DELETE /Products(1)` |

### NavigationRoutingConvention

| Method name | Route |
|---|---|
| `GetOrders(key)` | `GET /Products(1)/Orders` |
| `GetOrdersFromSpecial(key)` | `GET /Products(1)/Orders/Ns.Special` |
| `PostToOrders(key)` | `POST /Products(1)/Orders` |
| `PatchToOrders(key, relatedKey)` | `PATCH /Products(1)/Orders(5)` |
| `DeleteFromOrders(key, relatedKey)` | `DELETE /Products(1)/Orders(5)` |

### FunctionRoutingConvention

```csharp
// Bound to collection: GET /Products/Ns.GetWholeSalary(minSalary=1,maxSalary=10)
public IActionResult GetWholeSalary(int minSalary, int maxSalary) { }

// Bound to entity: GET /Products(1)/Ns.CheckStock(quantity=5)
public IActionResult CheckStock(int key, int quantity) { }
```

Function names in methods must match the EDM function name. The namespace qualifier is optional in URLs if `EnableUnqualifiedOperationCall = true`.

### ActionRoutingConvention

```csharp
// Bound to entity: POST /Products(1)/Ns.MarkAsSold
// Body contains action parameters as JSON
public IActionResult MarkAsSold(int key, ODataActionParameters parameters) { }

// Unbound: POST /odata/ResetData
// (handled by OperationImportRoutingConvention)
public IActionResult ResetData() { }
```

---

## Route Debug Middleware

Enable a debug endpoint that lists all registered OData routes:

```csharp
// Startup.Configure / program.cs
app.UseODataRouteDebug();  // accessible at GET /$odata

// Custom path
app.UseODataRouteDebug("debug/routes");
```

Navigate to `/{pattern}` in the browser to see all matched routes and templates.

---

## $batch Support

### MVC (conventional controllers)

```csharp
// Register batch handler per route
services.AddControllers().AddOData(opt =>
    opt.AddRouteComponents("odata", model, new DefaultODataBatchHandler()));

// Enable batch middleware in pipeline
app.UseODataBatching(); // must be before UseRouting/UseEndpoints
```

### Minimal API

```csharp
// Must be called early
app.UseODataMiniBatching("odata/$batch", model);
// or with custom handler:
app.UseODataMiniBatching("odata/$batch", model, new DefaultODataBatchHandler());
```

### Custom Batch Handler

```csharp
public class MyBatchHandler : DefaultODataBatchHandler
{
    public override async Task<IList<ODataBatchResponseItem>> ExecuteRequestMessagesAsync(
        IEnumerable<ODataBatchRequestItem> requests, RequestDelegate handler)
    {
        // custom pre/post processing
        return await base.ExecuteRequestMessagesAsync(requests, handler);
    }
}
```

---

## ODataQueryRequest Middleware

Allows `$filter`, `$select`, etc. to be sent in the request body via POST to a special endpoint:

```csharp
app.UseODataQueryRequest(); // enables POST /$query

// Client:
// POST /odata/$query
// Content-Type: text/plain
// Body: $filter=Price gt 10&$top=5
```

---

## Important Notes

- Conventions run in `Order` ascending. Lower order = higher priority.
- `AppliesToAction` returning `true` **stops** further conventions for that action.
- `AppliesToController` returning `false` **skips all actions** in that controller.
- A single action can be registered with multiple route templates (multiple selectors).
- The `key` parameter name in controller actions must match exactly (case-sensitive by default; set `EnablePropertyNameCaseInsensitive = true` for case-insensitive).
- Navigation property controller actions: the key parameter is the parent key; `relatedKey` is the child key.
- For multi-route setups, use `[ODataRouteComponent("prefix")]` to target a specific route.
