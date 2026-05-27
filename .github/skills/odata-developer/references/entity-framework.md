# Entity Framework Core Integration with Microsoft.AspNetCore.OData

## Overview

EF Core integrates with OData through `IQueryable<T>`. When a controller action returns `IQueryable<T>` and `[EnableQuery]` is present, OData translates `$filter`, `$orderby`, `$select`, `$top`, `$skip`, and `$count` into LINQ-to-SQL expressions that EF Core executes against the database. Only one round-trip to the DB is made.

---

## Packages

```xml
<PackageReference Include="Microsoft.AspNetCore.OData" Version="9.*" />
<PackageReference Include="Microsoft.EntityFrameworkCore" Version="9.*" />
<PackageReference Include="Microsoft.EntityFrameworkCore.SqlServer" Version="9.*" />
<!-- or Sqlite, Npgsql, InMemory etc. -->
```

---

## DbContext Setup

```csharp
public class AppDbContext : DbContext
{
    public AppDbContext(DbContextOptions<AppDbContext> options) : base(options) { }

    public DbSet<Product> Products => Set<Product>();
    public DbSet<Order> Orders => Set<Order>();
    public DbSet<Customer> Customers => Set<Customer>();

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        // Owned type (maps to complex type in OData)
        modelBuilder.Entity<Customer>()
            .OwnsOne(c => c.HomeAddress)
            .WithOwner();

        // Owned collection
        modelBuilder.Entity<Customer>()
            .OwnsMany(c => c.FavoriteAddresses)
            .WithOwner();

        // Regular navigation (entity reference)
        modelBuilder.Entity<Order>()
            .HasOne(o => o.Customer)
            .WithMany(c => c.Orders)
            .HasForeignKey(o => o.CustomerId);

        modelBuilder.Entity<Product>()
            .HasMany(p => p.Suppliers)
            .WithMany(s => s.Products);
    }
}
```

Register in DI:

```csharp
builder.Services.AddDbContext<AppDbContext>(opt =>
    opt.UseSqlServer(builder.Configuration.GetConnectionString("Default")));
// or for tests:
// opt.UseInMemoryDatabase(Guid.NewGuid().ToString())
// or SQLite:
// opt.UseSqlite("Data Source=app.db")
```

---

## Controller Pattern with EF Core

```csharp
public class ProductsController : ODataController
{
    private readonly AppDbContext _db;

    public ProductsController(AppDbContext db) => _db = db;

    // IQueryable<T> → EF Core + OData build one SQL query
    [EnableQuery]
    public IQueryable<Product> Get() => _db.Products;

    // Single entity — use SingleResult<T> with IQueryable for deferred execution
    [EnableQuery]
    public SingleResult<Product> Get(int key)
        => SingleResult.Create(_db.Products.Where(p => p.Id == key));

    // POST — async is recommended for all write operations
    public async Task<IActionResult> Post([FromBody] Product product)
    {
        _db.Products.Add(product);
        await _db.SaveChangesAsync();
        return Created(product);
    }

    // PATCH
    public async Task<IActionResult> Patch(int key, Delta<Product> delta)
    {
        var product = await _db.Products.FindAsync(key);
        if (product == null) return NotFound();
        delta.Patch(product);
        await _db.SaveChangesAsync();
        return Updated(product);
    }

    // DELETE
    public async Task<IActionResult> Delete(int key)
    {
        var product = await _db.Products.FindAsync(key);
        if (product == null) return NotFound();
        _db.Products.Remove(product);
        await _db.SaveChangesAsync();
        return NoContent();
    }
}
```

---

## IQueryable Translation

When `[EnableQuery]` intercepts the action result and the result is `IQueryable<T>`, it applies OData query options as LINQ expressions **before** enumeration. EF Core then translates the composed LINQ expression tree into a single SQL query.

| OData query option | LINQ translation | SQL |
|---|---|---|
| `$filter=Price gt 10` | `.Where(p => p.Price > 10)` | `WHERE Price > 10` |
| `$orderby=Name desc` | `.OrderByDescending(p => p.Name)` | `ORDER BY Name DESC` |
| `$top=5` | `.Take(5)` | `TOP 5` / `LIMIT 5` |
| `$skip=10` | `.Skip(10)` | `OFFSET 10` |
| `$count=true` | Separate `.Count()` query | `SELECT COUNT(*)` |
| `$select=Id,Name` | `.Select(...)` wrapper | Only selected columns |
| `$expand=Orders` | Nested join/include | `JOIN` or subquery |

**Key principle**: return `IQueryable<T>` (not `IEnumerable<T>`, `List<T>`, or `ToList()`) so that the OData → EF Core query pipeline can compose a single efficient query.

---

## $expand with EF Core

OData `$expand` is translated to LINQ `Select` projections rather than EF Core `.Include()`. This means EF Core executes a projected query with joins, without needing explicit `.Include()` calls on the `IQueryable`.

```csharp
// Correct — OData handles the join for $expand
[EnableQuery]
public IQueryable<Order> Get() => _db.Orders;  // no .Include() needed

// Request: GET /odata/Orders?$expand=Customer
// OData generates: SELECT o.*, c.* FROM Orders o LEFT JOIN Customers c ON ...
```

> **Do NOT** add `.Include()` calls for navigation properties controlled by `$expand` — it may cause double-loading or EF Core tracking conflicts.

---

## Lazy Loading (Avoid with OData)

Lazy loading (enabled via `UseLazyLoadingProxies()` or navigation property proxies) can cause **N+1 queries** when OData serializes the entity graph. **Disable lazy loading** and use explicit `$expand` instead.

```csharp
// ❌ Avoid
services.AddDbContext<AppDbContext>(opt =>
    opt.UseLazyLoadingProxies()  // causes N+1 with OData
       .UseSqlServer(...));

// ✅ Preferred
services.AddDbContext<AppDbContext>(opt =>
    opt.UseSqlServer(...));  // no lazy loading
```

---

## Owned Entities (Complex Types in OData)

EF Core `OwnsOne` / `OwnsMany` map to OData complex types. They are stored in the same table (or a shadow table) and have no independent identity.

```csharp
// EF Core
modelBuilder.Entity<Customer>().OwnsOne(c => c.HomeAddress).WithOwner();
modelBuilder.Entity<Customer>().OwnsMany(c => c.FavoriteAddresses).WithOwner();

// OData model builder (complex type auto-discovered when referenced)
builder.EntitySet<Customer>("Customers");
// Address is automatically registered as a complex type
```

### Known issue: Owned entities with `$select` and tracking

Querying `$select=HomeAddress` on an entity with an owned type **throws an EF Core exception** when change tracking is enabled:

```
A tracking query projects owned entity without corresponding owner in result.
Owned entities cannot be tracked without their owner...
```

**Fix**: disable change tracking for read queries:

```csharp
[EnableQuery]
public IQueryable<Customer> Get()
    => _db.Customers.AsNoTracking();  // ✅ prevents the owned entity tracking error

// Or per-request:
public Customer Get(int key)
{
    _context.ChangeTracker.QueryTrackingBehavior = QueryTrackingBehavior.NoTracking;
    return _context.Customers.FirstOrDefault(c => c.Id == key);
}
```

> **Best practice**: use `.AsNoTracking()` on all read-only OData endpoints.

---

## IAsyncEnumerable Support

EF Core's `.AsAsyncEnumerable()` is supported by `[EnableQuery]` for streaming results:

```csharp
[EnableQuery]
[HttpGet("odata/Products")]
[ODataRouteComponent]
public IAsyncEnumerable<Product> Get()
    => _db.Products.AsAsyncEnumerable();

// Also works with ActionResult<IAsyncEnumerable<T>>
[EnableQuery]
public ActionResult<IAsyncEnumerable<Product>> GetAll()
    => Ok(_db.Products.AsAsyncEnumerable());
```

> **Limitation**: `$count` with `IAsyncEnumerable` requires a separate DB query. EF Core does not execute a `COUNT(*)` from an async enumerable — `[EnableQuery]` falls back to materializing the collection for counting. Prefer `IQueryable<T>` when `$count=true` is expected.

---

## Minimal API with EF Core

```csharp
// Simple EF Core query exposed as OData endpoint
app.MapGet("/odata/products", (AppDbContext db) =>
    db.Products.AsNoTracking())
   .WithODataResult()
   .AddODataQueryEndpointFilter();

// With navigation (explicitly include before OData intercepts)
app.MapGet("/odata/schools", (AppDbContext db) =>
    db.Schools.Include(s => s.Students))
   .WithODataResult();

// Manual query with ODataQueryOptions
app.MapGet("/odata/products", (AppDbContext db, ODataQueryOptions<Product> opts) =>
    opts.ApplyTo(db.Products.AsNoTracking()))
   .WithODataResult();
```

> **Note**: For Minimal API, if you use `.Include()`, OData `$expand` may produce duplicate data. Prefer one approach: either let OData manage `$expand` via `IQueryable` without `.Include()`, or manually include and disable `$expand` in validation settings.

---

## Concurrency / ETags

OData supports optimistic concurrency via ETags using the `[Timestamp]` or `[ConcurrencyCheck]` attributes:

```csharp
public class Product
{
    public int Id { get; set; }
    public string Name { get; set; }

    [Timestamp]
    public byte[] RowVersion { get; set; }
}

// EF Core: configure as concurrency token
modelBuilder.Entity<Product>()
    .Property(p => p.RowVersion)
    .IsRowVersion();

// OData model builder: mark as concurrency token
builder.EntityType<Product>()
    .Property(p => p.RowVersion)
    .IsConcurrencyToken();
```

In the controller, check ETags:

```csharp
public async Task<IActionResult> Patch(int key, Delta<Product> delta)
{
    var product = await _db.Products.FindAsync(key);
    if (product == null) return NotFound();

    // OData ETag validation — compares request If-Match header
    Request.GetEtag(delta, out ETag etag);  // uses IETagHandler

    delta.Patch(product);
    try
    {
        await _db.SaveChangesAsync();
    }
    catch (DbUpdateConcurrencyException)
    {
        return Conflict();
    }
    return Updated(product);
}
```

---

## Paging with EF Core

### Server-driven paging (PageSize on EnableQuery)

```csharp
[EnableQuery(PageSize = 20)]
public IQueryable<Product> Get() => _db.Products;
// OData automatically adds @odata.nextLink to the response
```

### Manual paging with PageResult<T>

```csharp
public async Task<PageResult<Product>> Get(ODataQueryOptions<Product> opts)
{
    var query = _db.Products.AsNoTracking();
    var total = await query.CountAsync();

    var applied = (IQueryable<Product>)opts.ApplyTo(query,
        new ODataQuerySettings { PageSize = 20 });

    var items = await applied.ToListAsync();
    var nextLink = Request.GetNextPageLink(pageSize: 20, instance: items, objClrType: typeof(Product));
    return new PageResult<Product>(items, nextLink, total);
}
```

---

## Performance Recommendations

| Recommendation | Reason |
|---|---|
| Return `IQueryable<T>`, not `IEnumerable<T>` or `List<T>` | Single DB query with all OData clauses pushed to SQL |
| Use `.AsNoTracking()` on read endpoints | Reduces EF Core overhead; required for owned-entity `$select` |
| Avoid `.Include()` for navigations used in `$expand` | OData generates projections; `.Include()` is redundant and may cause issues |
| Disable lazy loading | Prevents N+1 queries during OData serialization |
| Use `IAsyncEnumerable<T>` for streaming large datasets | Allows streaming without buffering the full result |
| Set `PageSize` on `[EnableQuery]` or `ODataQuerySettings` | Prevents unbounded queries from reaching the DB |
| Add database indexes for common `$filter` and `$orderby` columns | OData filters translate directly to SQL predicates |
| Use `[Count]`, `[Filter]`, `[OrderBy]` attributes on model types | Restricts which operations EF Core must support at the DB level |

---

## DTO Projection Pattern

When you want to expose a DTO instead of the EF entity directly (e.g., to hide internal fields or reshape the graph), project before returning to OData:

```csharp
// ❌ Avoid: returning EF entities with sensitive fields
[EnableQuery]
public IQueryable<Product> Get() => _db.Products;

// ✅ Better: project to DTO — OData $filter/$orderby still works
[EnableQuery]
public IQueryable<ProductDto> Get()
    => _db.Products.Select(p => new ProductDto
    {
        Id = p.Id,
        Name = p.Name,
        PriceFormatted = $"${p.Price:F2}"
    });
```

> **Limitation**: OData `$filter` and `$orderby` must reference properties that exist in the **DTO** type and that EF Core can translate to SQL from the projection. Computed properties using C# methods that EF Core cannot translate will cause a runtime exception.

---

## Common Issues and Fixes

| Issue | Cause | Fix |
|---|---|---|
| "A tracking query projects owned entity without corresponding owner" | EF tracking + `$select` on owned type | Use `.AsNoTracking()` |
| N+1 queries | Lazy loading enabled | Disable `UseLazyLoadingProxies()` |
| `$expand` returns no data | Navigation property missing from EDM model | Register the navigation in `ODataConventionModelBuilder` |
| `$filter` on a computed property fails | EF Core cannot translate to SQL | Evaluate client-side or use a stored column |
| `$count=true` is slow | Full table scan | Add an index; use `EnableQuery(MaxTop = N)` to limit |
| EF Core `InvalidOperationException` during serialization | DbContext accessed after request scope ends | Ensure `DbContext` lifetime is `Scoped` (default) and is not shared across threads |
| Enum values in `$filter` sent as integers by EF Core | EF Core value converter replaces enum with int | Known limitation — custom `IFilterBinder` or store enums as strings |
