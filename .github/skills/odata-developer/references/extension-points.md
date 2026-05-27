# OData Extension Points & Namespace Map

## Services (per-route DI — override inside `AddRouteComponents(…, svcs => …)`)

| Interface / Base Class | Default Implementation | What to Override |
|---|---|---|
| `IODataSerializerProvider` | `ODataSerializerProvider` | `GetEdmTypeSerializer`, `GetODataPayloadSerializer` |
| `IODataDeserializerProvider` | `ODataDeserializerProvider` | `GetEdmTypeDeserializer`, `GetODataDeserializer` |
| `ODataResourceSerializer` | *(concrete)* | `CreateResource`, `CreateNavigationLink`, `CreateSelfLink`, `WriteObjectInlineAsync` |
| `ODataResourceDeserializer` | *(concrete)* | `ReadAsync`, `ApplyStructuralPropertiesAsync`, `ApplyStructuralProperty` |
| `ODataResourceSetSerializer` | *(concrete)* | `WriteObjectInlineAsync`, `CreateODataFeed` |
| `ODataResourceSetDeserializer` | *(concrete)* | `ReadInline` |
| `ODataPrimitiveSerializer` | *(concrete)* | `CreateODataPrimitiveValue` |
| `ODataEnumSerializer` | *(concrete)* | `CreateODataEnumValue` |
| `ODataBatchHandler` | `DefaultODataBatchHandler` | `ExecuteRequestMessagesAsync` |
| `IETagHandler` | `DefaultODataETagHandler` | `ParseETag`, `CreateETag` |

## Services (global — override in main DI container)

| Interface / Base Class | Default Implementation | What to Override |
|---|---|---|
| `IODataTypeMapper` | `DefaultODataTypeMapper` | `GetEdmPrimitiveType`, `GetClrPrimitiveType`, `GetClrType` |
| `IODataPathTemplateParser` | *(internal)* | Full URL template parsing |

## Routing Extension Points

| Extension Point | How to Use |
|---|---|
| `IODataControllerActionConvention` | Implement and add to `ODataOptions.Conventions` |
| `[ODataAttributeRouting]` | Opt a controller/action into OData routing |
| `[ODataIgnored]` | Opt an action out of OData routing |
| `[ODataRouteComponent("prefix")]` | Bind controller to a specific route component prefix |
| `ODataRouteOptions` | Configure `EnableKeyAsSegment`, `EnableNonParenthesisForEmptyParameterFunction`, `EnableQualifiedOperationCall`, `EnableUnqualifiedOperationCall` |

## Query Extension Points

| Extension Point | How to Use |
|---|---|
| `EnableQueryAttribute` | Subclass, override `ValidateQuery` or `CreateQueryOptionsOnExecuting` |
| `IFilterBinder` | Custom LINQ expression for `$filter` |
| `ISelectExpandBinder` | Custom `$select`/`$expand` LINQ |
| `IOrderByBinder` | Custom `$orderby` LINQ |
| `ISearchBinder` | Custom `$search` LINQ |
| `IODataQueryRequestParser` | Parse a custom `$query` POST body |
| `IODataQueryEndpointFilter` | Custom Minimal API query endpoint filter |

## Namespace Map

| Namespace | Key Types |
|---|---|
| `Microsoft.AspNetCore.OData` | `ODataOptions`, `ODataMiniOptions`, `AddOData()`, `UseOData*()` |
| `Microsoft.AspNetCore.OData.Routing.Controllers` | `ODataController`, `MetadataController` |
| `Microsoft.AspNetCore.OData.Routing.Conventions` | `IODataControllerActionConvention`, all built-in conventions |
| `Microsoft.AspNetCore.OData.Routing.Attributes` | `[ODataAttributeRouting]`, `[ODataIgnored]`, `[ODataRouteComponent]` |
| `Microsoft.AspNetCore.OData.Formatter.Serialization` | `ODataResourceSerializer`, `ODataResourceSetSerializer`, `IODataSerializerProvider` |
| `Microsoft.AspNetCore.OData.Formatter.Deserialization` | `ODataResourceDeserializer`, `ODataResourceSetDeserializer`, `IODataDeserializerProvider` |
| `Microsoft.AspNetCore.OData.Query` | `EnableQueryAttribute`, `ODataQueryOptions<T>`, `ODataQuerySettings` |
| `Microsoft.AspNetCore.OData.Query.Expressions` | `IFilterBinder`, `ISelectExpandBinder`, `IOrderByBinder`, `FilterBinder` |
| `Microsoft.AspNetCore.OData.Query.Validator` | `ODataValidationSettings`, `FilterQueryValidator` |
| `Microsoft.AspNetCore.OData.Deltas` | `Delta<T>`, `DeltaSet<T>` |
| `Microsoft.AspNetCore.OData.Results` | `CreatedODataResult<T>`, `UpdatedODataResult<T>`, `SingleResult<T>`, `PageResult<T>` |
| `Microsoft.AspNetCore.OData.Edm` | `EdmModelExtensions`, `EdmHelpers`, `IODataTypeMapper` |
| `Microsoft.AspNetCore.OData.Extensions` | `HttpRequestExtensions`, `HttpContextExtensions` |
| `Microsoft.AspNetCore.OData.Batch` | `ODataBatchHandler`, `DefaultODataBatchHandler` |
| `Microsoft.OData.ModelBuilder` | `ODataConventionModelBuilder`, `ODataModelBuilder` |
