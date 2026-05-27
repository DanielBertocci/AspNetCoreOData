# EDM Model Building in Microsoft.AspNetCore.OData

## Overview

The Entity Data Model (EDM) is the backbone of every OData service. It describes entity types, complex types, enumerations, navigation properties, functions, and actions. The library supports two approaches: **ODataConventionModelBuilder** (convention-based, recommended) and **hand-crafted IEdmModel** (via `EdmModel` from `Microsoft.OData.Edm`).

---

## Approach 1: ODataConventionModelBuilder (Recommended)

`ODataConventionModelBuilder` lives in the `Microsoft.OData.ModelBuilder` NuGet package (referenced transitively). It uses reflection and conventions to map CLR types to EDM types automatically.

```csharp
using Microsoft.OData.ModelBuilder;
using Microsoft.OData.Edm;

public static IEdmModel BuildModel()
{
    var builder = new ODataConventionModelBuilder();

    // Entity sets
    builder.EntitySet<Product>("Products");
    builder.EntitySet<Order>("Orders");

    // Singleton
    builder.Singleton<Order>("BestOrder");

    // Entity type with composite key
    builder.EntitySet<Person>("People")
           .EntityType.HasKey(p => new { p.FirstName, p.LastName });

    // Enum type (discovered automatically if referenced by entity)
    builder.EnumType<Color>();

    // Unbound function
    var fn = builder.Function("CalculateTax").Returns<decimal>();
    fn.Parameter<decimal>("amount");
    fn.Parameter<string>("region").Optional();

    // Unbound action
    var act = builder.Action("ResetData");

    // Bound function on collection
    var getBySku = builder.EntityType<Product>()
        .Collection
        .Function("GetBySku")
        .ReturnsFromEntitySet<Product>("Products");
    getBySku.Parameter<string>("sku");
    getBySku.IsComposable = true; // allows further path segments after the function

    // Bound function on entity
    var checkStock = builder.EntityType<Product>()
        .Function("CheckStock")
        .Returns<bool>();
    checkStock.Parameter<int>("quantity");

    // Bound action on entity
    var markSold = builder.EntityType<Product>().Action("MarkAsSold");
    markSold.Parameter<int>("quantity");

    // Function with optional parameters and default values
    var wholeSalary = builder.EntityType<Product>()
        .Collection
        .Function("GetWholeSalary")
        .ReturnsCollectionFromEntitySet<Order>("Orders");
    wholeSalary.Parameter<int>("minSalary");
    wholeSalary.Parameter<int>("maxSalary").Optional();
    wholeSalary.Parameter<string>("aveSalary").HasDefaultValue("129");

    return builder.GetEdmModel();
}
```

### Key Conventions Applied Automatically

| Convention | Behavior |
|---|---|
| `[Key]` attribute or property named `Id` / `{TypeName}Id` | Marks as entity key |
| `[Required]` | Sets nullable = false |
| `[MaxLength]` | Sets max length |
| `[NotMapped]` / `[JsonIgnore]` | Excludes property from EDM |
| Navigation properties | Discovered and wired up automatically |
| Derived classes | Inheritance automatically detected |
| `[Contained]` | Marks navigation as containment |
| `[AutoExpand]` | Auto-expands navigation on query |
| `[AutoExpandAll]` | Auto-expands all navigations |
| `[Count]`, `[Filter]`, `[OrderBy]`, `[Select]`, `[Expand]` | Model-bound query settings |

### ODataModelBuilder (manual conventions)

`ODataModelBuilder` gives full control without auto-discovery. Use when conventions are unwanted:

```csharp
var builder = new ODataModelBuilder();
var product = builder.EntityType<Product>();
product.HasKey(p => p.Id);
product.Property(p => p.Name);
product.Property(p => p.Price);

var products = builder.EntitySet<Product>("Products");
// Register navigation bindings manually
```

---

## Approach 2: Hand-crafted IEdmModel

Use `EdmModel` from `Microsoft.OData.Edm` when you need full control — e.g., dynamic or runtime-generated models.

```csharp
using Microsoft.OData.Edm;

public static IEdmModel BuildEdmModelByHand()
{
    var model = new EdmModel();

    // Namespace
    const string ns = "MyApp";

    // Entity type
    var productType = new EdmEntityType(ns, "Product");
    var idProp = productType.AddStructuralProperty("Id", EdmPrimitiveTypeKind.Int32, isNullable: false);
    productType.AddKeys(idProp);
    productType.AddStructuralProperty("Name", EdmPrimitiveTypeKind.String, isNullable: true);
    productType.AddStructuralProperty("Price", EdmPrimitiveTypeKind.Decimal, isNullable: false);
    model.AddElement(productType);

    // Complex type
    var addressType = new EdmComplexType(ns, "Address");
    addressType.AddStructuralProperty("Street", EdmPrimitiveTypeKind.String, isNullable: true);
    addressType.AddStructuralProperty("City", EdmPrimitiveTypeKind.String, isNullable: true);
    model.AddElement(addressType);

    // Enum type
    var colorType = new EdmEnumType(ns, "Color");
    colorType.AddMember("Red", new EdmEnumMemberValue(0));
    colorType.AddMember("Green", new EdmEnumMemberValue(1));
    colorType.AddMember("Blue", new EdmEnumMemberValue(2));
    model.AddElement(colorType);

    // Entity container (required)
    var container = new EdmEntityContainer(ns, "DefaultContainer");
    model.AddElement(container);

    // Entity set
    var productsSet = container.AddEntitySet("Products", productType);

    // Unbound function
    var calcTaxFn = new EdmFunction(ns, "CalculateTax", EdmCoreModel.Instance.GetDecimal(isNullable: false));
    calcTaxFn.AddParameter("amount", EdmCoreModel.Instance.GetDecimal(isNullable: false));
    model.AddElement(calcTaxFn);
    container.AddFunctionImport("CalculateTax", calcTaxFn, null, includeInServiceDocument: true);

    // Unbound action
    var resetAct = new EdmAction(ns, "ResetData", null);
    model.AddElement(resetAct);
    container.AddActionImport("ResetData", resetAct);

    // Bound function (collection)
    var getBySku = new EdmFunction(ns, "GetBySku",
        new EdmEntityTypeReference(productType, isNullable: false),
        isBound: true, entitySetPathExpression: new EdmPathExpression("bindingParam/Products"), isComposable: true);
    getBySku.AddParameter("bindingParam", new EdmCollectionTypeReference(new EdmCollectionType(new EdmEntityTypeReference(productType, false))));
    getBySku.AddParameter("sku", EdmCoreModel.Instance.GetString(isNullable: false));
    model.AddElement(getBySku);

    return model;
}
```

### Hand-crafted model - Primitive types quick reference

| CLR Type | EdmPrimitiveTypeKind |
|---|---|
| `int` | `Int32` |
| `long` | `Int64` |
| `string` | `String` |
| `bool` | `Boolean` |
| `decimal` | `Decimal` |
| `double` | `Double` |
| `float` | `Single` |
| `Guid` | `Guid` |
| `DateTime` | Not supported — use `DateTimeOffset` |
| `DateTimeOffset` | `DateTimeOffset` |
| `TimeSpan` | `Duration` |
| `byte[]` | `Binary` |
| `DateOnly` | `Date` |
| `TimeOnly` | `TimeOfDay` |

---

## Multiple Models / Route Components

Register one model per route prefix. The prefix can be empty string for the default route.

```csharp
services.AddControllers().AddOData(opt =>
{
    opt.AddRouteComponents(BuildModelV1());                 // default route: /Products
    opt.AddRouteComponents("v1", BuildModelV1());           // /v1/Products
    opt.AddRouteComponents("v2", BuildModelV2());           // /v2/Products
    opt.AddRouteComponents("v3", BuildModelV3(), services =>
    {
        // replace a built-in service for this route only
        services.AddSingleton<IODataSerializerProvider, MySerializerProvider>();
    });
});
```

Each route component has its own DI scope — you can override serializers, deserializers, and other OData services per route.

---

## Model Annotations (EdmModelExtensions / ODataConventionModelBuilder)

Annotations extend the model with metadata consumed by the framework.

```csharp
// Using builder (preferred)
builder.EntitySet<Product>("Products")
    .EntityType
    .Count()           // enable $count
    .Filter()          // enable $filter (all properties)
    .OrderBy("Name", "Price")  // enable $orderby for specific properties
    .Select()          // enable $select
    .Expand(5);        // enable $expand with max depth 5

// Per-property model-bound settings
builder.EntityType<Product>()
    .Property(p => p.Name)
    .IsFilterable()
    .IsSortable();
```

Using attributes on the CLR type:

```csharp
[Count]
[Filter]
[OrderBy]
[Select]
[Expand(MaxDepth = 3)]
public class Product
{
    public int Id { get; set; }

    [Filter] // property-level
    [OrderBy]
    public string Name { get; set; }

    [AutoExpand]
    public Category Category { get; set; }

    [NotFilterable]
    public string InternalCode { get; set; }
}
```

---

## Inheritance / Type Casting

Derived types are automatically added by `ODataConventionModelBuilder` when they are referenced. To manually control:

```csharp
builder.EntityType<SpecialProduct>().DerivesFrom<Product>();
```

Cast segments appear in URLs as:
- `GET /Products/Namespace.SpecialProduct` — collection cast
- `GET /Products(1)/Namespace.SpecialProduct` — single entity cast

In controllers, convention routing maps method suffixes like `GetFromSpecialProduct` or `GetProductsFromSpecialProduct`.

---

## Navigation Properties and Containment

```csharp
// Regular navigation (by reference)
builder.EntityType<Order>()
    .HasOptional(o => o.Customer)
    .CascadeOnDelete(false);

// Contained navigation (child is part of parent, not standalone)
builder.EntityType<Order>()
    .ContainsMany(o => o.Items);  // Items are contained
// or with [Contained] attribute on the property
```

Contained resources do not have their own entity set but are accessed via parent path:
`GET /Orders(1)/Items` or `GET /Orders(1)/Items(5)`

---

## Alternate Keys

```csharp
// ODataConventionModelBuilder supports alternate keys via annotations
builder.EntityType<Product>()
    .HasAlternateKey(p => p.Sku);

// Hand-crafted: add annotation manually using EdmModelExtensions from OData.net
```

---

## Action vs Function

| | Action | Function |
|---|---|---|
| HTTP verb | POST | GET |
| Side effects | Yes | No (read-only) |
| Return value | Optional | Required |
| URL parameters | Request body | URL path/query |
| Overloads | Not supported | Supported (by parameter signature) |

---

## Important Notes

- **Never expose `EdmModel` to external consumers** — always return `IEdmModel`.
- `ODataConventionModelBuilder.GetEdmModel()` can only be called once.
- Register all entity sets, singletons, functions, and actions **before** calling `GetEdmModel()`.
- For complex collections as function parameters, use `.CollectionParameter<T>()`.
- `IsComposable = true` on functions enables additional path segments after the function call.
