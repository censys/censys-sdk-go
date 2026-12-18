# Collections

## Overview

Endpoints related to the Collections product

### Available Operations

* [List](#list) - List collections
* [Create](#create) - Create a collection
* [Delete](#delete) - Delete a collection
* [Get](#get) - Get a collection
* [Update](#update) - Update a collection
* [ListEvents](#listevents) - Get a collection's events
* [Aggregate](#aggregate) - Aggregate results for a search query within a collection
* [Search](#search) - Run a search query within a collection

## List

List all collections for an organization. Retrieved information includes collection ID, name, query, description, status, and asset count.<br><br>This endpoint does not cost credits to execute.

### Example Usage

<!-- UsageSnippet language="go" operationID="v3-collections-crud-list" method="get" path="/v3/collections" -->
```go
package main

import(
	"context"
	"github.com/censys/censys-sdk-go/models/components"
	censyssdkgo "github.com/censys/censys-sdk-go"
	"github.com/censys/censys-sdk-go/models/operations"
	"log"
)

func main() {
    ctx := context.Background()

    s := censyssdkgo.New(
        censyssdkgo.WithOrganizationID("<id>"),
        censyssdkgo.WithSecurity(components.Security{
            PersonalAccessToken: censyssdkgo.Pointer("<YOUR_BEARER_TOKEN_HERE>"),
        }),
    )

    res, err := s.Collections.List(ctx, operations.V3CollectionsCrudListRequest{
        PageToken: censyssdkgo.Pointer("<next_page_token>"),
        PageSize: censyssdkgo.Pointer[int64](1),
        CollectionStatuses: []operations.CollectionStatuses{
            operations.CollectionStatusesPopulating,
            operations.CollectionStatusesActive,
        },
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.ResponseEnvelopeListCollectionsResponseV1 != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                              | [context.Context](https://pkg.go.dev/context#Context)                                              | :heavy_check_mark:                                                                                 | The context to use for the request.                                                                |
| `request`                                                                                          | [operations.V3CollectionsCrudListRequest](../../models/operations/v3collectionscrudlistrequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |
| `opts`                                                                                             | [][operations.Option](../../models/operations/option.md)                                           | :heavy_minus_sign:                                                                                 | The options for this request.                                                                      |

### Response

**[*operations.V3CollectionsCrudListResponse](../../models/operations/v3collectionscrudlistresponse.md), error**

### Errors

| Error Type                    | Status Code                   | Content Type                  |
| ----------------------------- | ----------------------------- | ----------------------------- |
| sdkerrors.AuthenticationError | 401                           | application/json              |
| sdkerrors.ErrorModel          | 400, 403                      | application/problem+json      |
| sdkerrors.ErrorModel          | 500                           | application/problem+json      |
| sdkerrors.SDKError            | 4XX, 5XX                      | \*/\*                         |

## Create

Create a new [collection](https://docs.censys.com/docs/platform-collections).<br><br>In a SOC environment, use this endpoint to save a query as a dynamic asset group, such as all internet-facing RDP hosts or a threat's footprint, so SOC monitoring and reporting stay scoped as assets change.<br><br>This endpoint does not cost credits to execute.

### Example Usage

<!-- UsageSnippet language="go" operationID="v3-collections-crud-create" method="post" path="/v3/collections" -->
```go
package main

import(
	"context"
	"github.com/censys/censys-sdk-go/models/components"
	censyssdkgo "github.com/censys/censys-sdk-go"
	"github.com/censys/censys-sdk-go/models/operations"
	"log"
)

func main() {
    ctx := context.Background()

    s := censyssdkgo.New(
        censyssdkgo.WithOrganizationID("<id>"),
        censyssdkgo.WithSecurity(components.Security{
            PersonalAccessToken: censyssdkgo.Pointer("<YOUR_BEARER_TOKEN_HERE>"),
        }),
    )

    res, err := s.Collections.Create(ctx, operations.V3CollectionsCrudCreateRequest{
        CrudCreateInputBody: &components.CrudCreateInputBody{
            Description: censyssdkgo.Pointer("Hosts with services with AsyncRAT indicator in cert subject DN"),
            Name: "Hosts services with AsyncRAT indicator",
            Query: "host.services.cert.parsed.subject_dn: \"asyncrat\"",
        },
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.ResponseEnvelopeCollection != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                              | Type                                                                                                   | Required                                                                                               | Description                                                                                            |
| ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                                  | [context.Context](https://pkg.go.dev/context#Context)                                                  | :heavy_check_mark:                                                                                     | The context to use for the request.                                                                    |
| `request`                                                                                              | [operations.V3CollectionsCrudCreateRequest](../../models/operations/v3collectionscrudcreaterequest.md) | :heavy_check_mark:                                                                                     | The request object to use for the request.                                                             |
| `opts`                                                                                                 | [][operations.Option](../../models/operations/option.md)                                               | :heavy_minus_sign:                                                                                     | The options for this request.                                                                          |

### Response

**[*operations.V3CollectionsCrudCreateResponse](../../models/operations/v3collectionscrudcreateresponse.md), error**

### Errors

| Error Type                    | Status Code                   | Content Type                  |
| ----------------------------- | ----------------------------- | ----------------------------- |
| sdkerrors.AuthenticationError | 401                           | application/json              |
| sdkerrors.ErrorModel          | 400, 403, 409, 412, 422       | application/problem+json      |
| sdkerrors.ErrorModel          | 500                           | application/problem+json      |
| sdkerrors.SDKError            | 4XX, 5XX                      | \*/\*                         |

## Delete

Delete a collection.<br><br>This endpoint does not cost credits to execute.

### Example Usage

<!-- UsageSnippet language="go" operationID="v3-collections-crud-delete" method="delete" path="/v3/collections/{collection_uid}" -->
```go
package main

import(
	"context"
	"github.com/censys/censys-sdk-go/models/components"
	censyssdkgo "github.com/censys/censys-sdk-go"
	"github.com/censys/censys-sdk-go/models/operations"
	"log"
)

func main() {
    ctx := context.Background()

    s := censyssdkgo.New(
        censyssdkgo.WithOrganizationID("<id>"),
        censyssdkgo.WithSecurity(components.Security{
            PersonalAccessToken: censyssdkgo.Pointer("<YOUR_BEARER_TOKEN_HERE>"),
        }),
    )

    res, err := s.Collections.Delete(ctx, operations.V3CollectionsCrudDeleteRequest{
        CollectionUID: "11111111-2222-3333-4444-555555555555",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                              | Type                                                                                                   | Required                                                                                               | Description                                                                                            |
| ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                                  | [context.Context](https://pkg.go.dev/context#Context)                                                  | :heavy_check_mark:                                                                                     | The context to use for the request.                                                                    |
| `request`                                                                                              | [operations.V3CollectionsCrudDeleteRequest](../../models/operations/v3collectionscruddeleterequest.md) | :heavy_check_mark:                                                                                     | The request object to use for the request.                                                             |
| `opts`                                                                                                 | [][operations.Option](../../models/operations/option.md)                                               | :heavy_minus_sign:                                                                                     | The options for this request.                                                                          |

### Response

**[*operations.V3CollectionsCrudDeleteResponse](../../models/operations/v3collectionscruddeleteresponse.md), error**

### Errors

| Error Type                    | Status Code                   | Content Type                  |
| ----------------------------- | ----------------------------- | ----------------------------- |
| sdkerrors.AuthenticationError | 401                           | application/json              |
| sdkerrors.ErrorModel          | 400, 403, 404                 | application/problem+json      |
| sdkerrors.ErrorModel          | 500                           | application/problem+json      |
| sdkerrors.SDKError            | 4XX, 5XX                      | \*/\*                         |

## Get

Retrieve information about a collection. Retrieved information includes its name, query, description, status, and asset count. Use it to confirm it still reflects the scope you intend to monitor.<br><br>This endpoint does not cost credits to execute.

### Example Usage

<!-- UsageSnippet language="go" operationID="v3-collections-crud-get" method="get" path="/v3/collections/{collection_uid}" -->
```go
package main

import(
	"context"
	"github.com/censys/censys-sdk-go/models/components"
	censyssdkgo "github.com/censys/censys-sdk-go"
	"github.com/censys/censys-sdk-go/models/operations"
	"log"
)

func main() {
    ctx := context.Background()

    s := censyssdkgo.New(
        censyssdkgo.WithOrganizationID("<id>"),
        censyssdkgo.WithSecurity(components.Security{
            PersonalAccessToken: censyssdkgo.Pointer("<YOUR_BEARER_TOKEN_HERE>"),
        }),
    )

    res, err := s.Collections.Get(ctx, operations.V3CollectionsCrudGetRequest{
        CollectionUID: "11111111-2222-3333-4444-555555555555",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.ResponseEnvelopeCollection != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                        | Type                                                                                             | Required                                                                                         | Description                                                                                      |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                            | [context.Context](https://pkg.go.dev/context#Context)                                            | :heavy_check_mark:                                                                               | The context to use for the request.                                                              |
| `request`                                                                                        | [operations.V3CollectionsCrudGetRequest](../../models/operations/v3collectionscrudgetrequest.md) | :heavy_check_mark:                                                                               | The request object to use for the request.                                                       |
| `opts`                                                                                           | [][operations.Option](../../models/operations/option.md)                                         | :heavy_minus_sign:                                                                               | The options for this request.                                                                    |

### Response

**[*operations.V3CollectionsCrudGetResponse](../../models/operations/v3collectionscrudgetresponse.md), error**

### Errors

| Error Type                    | Status Code                   | Content Type                  |
| ----------------------------- | ----------------------------- | ----------------------------- |
| sdkerrors.AuthenticationError | 401                           | application/json              |
| sdkerrors.ErrorModel          | 400, 403, 404                 | application/problem+json      |
| sdkerrors.ErrorModel          | 500                           | application/problem+json      |
| sdkerrors.SDKError            | 4XX, 5XX                      | \*/\*                         |

## Update

Update a collection's name, description, query, and/or privacy.<br><br>This endpoint does not cost credits to execute.

### Example Usage

<!-- UsageSnippet language="go" operationID="v3-collections-crud-update" method="put" path="/v3/collections/{collection_uid}" -->
```go
package main

import(
	"context"
	"github.com/censys/censys-sdk-go/models/components"
	censyssdkgo "github.com/censys/censys-sdk-go"
	"github.com/censys/censys-sdk-go/models/operations"
	"log"
)

func main() {
    ctx := context.Background()

    s := censyssdkgo.New(
        censyssdkgo.WithOrganizationID("<id>"),
        censyssdkgo.WithSecurity(components.Security{
            PersonalAccessToken: censyssdkgo.Pointer("<YOUR_BEARER_TOKEN_HERE>"),
        }),
    )

    res, err := s.Collections.Update(ctx, operations.V3CollectionsCrudUpdateRequest{
        CollectionUID: "11111111-2222-3333-4444-555555555555",
        CrudUpdateInputBody: &components.CrudUpdateInputBody{
            Description: censyssdkgo.Pointer("Hosts with services with AsyncRAT indicator in cert subject DN"),
            Name: "Hosts services with AsyncRAT indicator",
            Query: "host.services.cert.parsed.subject_dn: \"asyncrat\"",
        },
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.ResponseEnvelopeCollection != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                              | Type                                                                                                   | Required                                                                                               | Description                                                                                            |
| ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                                  | [context.Context](https://pkg.go.dev/context#Context)                                                  | :heavy_check_mark:                                                                                     | The context to use for the request.                                                                    |
| `request`                                                                                              | [operations.V3CollectionsCrudUpdateRequest](../../models/operations/v3collectionscrudupdaterequest.md) | :heavy_check_mark:                                                                                     | The request object to use for the request.                                                             |
| `opts`                                                                                                 | [][operations.Option](../../models/operations/option.md)                                               | :heavy_minus_sign:                                                                                     | The options for this request.                                                                          |

### Response

**[*operations.V3CollectionsCrudUpdateResponse](../../models/operations/v3collectionscrudupdateresponse.md), error**

### Errors

| Error Type                    | Status Code                   | Content Type                  |
| ----------------------------- | ----------------------------- | ----------------------------- |
| sdkerrors.AuthenticationError | 401                           | application/json              |
| sdkerrors.ErrorModel          | 400, 403, 404, 412            | application/problem+json      |
| sdkerrors.ErrorModel          | 500                           | application/problem+json      |
| sdkerrors.SDKError            | 4XX, 5XX                      | \*/\*                         |

## ListEvents

Retrieve the event history for a collection. This includes the addition or removal of assets as well as collection status changes.<br><br>In a SOC environment, use this endpoint to see which assets were added or removed and when, to catch new exposure or unexpected changes in a monitored scope.<br><br>This endpoint does not cost credits to execute.

### Example Usage

<!-- UsageSnippet language="go" operationID="v3-collections-list-events" method="get" path="/v3/collections/{collection_uid}/events" -->
```go
package main

import(
	"context"
	"github.com/censys/censys-sdk-go/models/components"
	censyssdkgo "github.com/censys/censys-sdk-go"
	"github.com/censys/censys-sdk-go/types"
	"github.com/censys/censys-sdk-go/models/operations"
	"log"
)

func main() {
    ctx := context.Background()

    s := censyssdkgo.New(
        censyssdkgo.WithOrganizationID("<id>"),
        censyssdkgo.WithSecurity(components.Security{
            PersonalAccessToken: censyssdkgo.Pointer("<YOUR_BEARER_TOKEN_HERE>"),
        }),
    )

    res, err := s.Collections.ListEvents(ctx, operations.V3CollectionsListEventsRequest{
        CollectionUID: "11111111-2222-3333-4444-555555555555",
        PageSize: censyssdkgo.Pointer[int](1),
        PageToken: censyssdkgo.Pointer("<next_page_token>"),
        StartTime: types.MustNewTimeFromString("2025-01-01T00:00:00Z"),
        EndTime: types.MustNewTimeFromString("2025-01-02T00:00:00Z"),
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.ResponseEnvelopeCollectionEventsResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                              | Type                                                                                                   | Required                                                                                               | Description                                                                                            |
| ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                                  | [context.Context](https://pkg.go.dev/context#Context)                                                  | :heavy_check_mark:                                                                                     | The context to use for the request.                                                                    |
| `request`                                                                                              | [operations.V3CollectionsListEventsRequest](../../models/operations/v3collectionslisteventsrequest.md) | :heavy_check_mark:                                                                                     | The request object to use for the request.                                                             |
| `opts`                                                                                                 | [][operations.Option](../../models/operations/option.md)                                               | :heavy_minus_sign:                                                                                     | The options for this request.                                                                          |

### Response

**[*operations.V3CollectionsListEventsResponse](../../models/operations/v3collectionslisteventsresponse.md), error**

### Errors

| Error Type                    | Status Code                   | Content Type                  |
| ----------------------------- | ----------------------------- | ----------------------------- |
| sdkerrors.AuthenticationError | 401                           | application/json              |
| sdkerrors.ErrorModel          | 400, 403, 404, 422            | application/problem+json      |
| sdkerrors.ErrorModel          | 500                           | application/problem+json      |
| sdkerrors.SDKError            | 4XX, 5XX                      | \*/\*                         |

## Aggregate

Aggregate results for a Platform search query that targets a collection's assets. This functionality is equivalent to the [Report Builder](https://docs.censys.com/docs/platform-report-builder#/) in the Platform web UI.<br><br>In a SOC environment, use this endpoint to count and bucket matches by field, such as port, country, or software, inside a collection so you can spot exposure trends without pulling every asset.

### Example Usage

<!-- UsageSnippet language="go" operationID="v3-collections-search-aggregate" method="post" path="/v3/collections/{collection_uid}/search/aggregate" -->
```go
package main

import(
	"context"
	"github.com/censys/censys-sdk-go/models/components"
	censyssdkgo "github.com/censys/censys-sdk-go"
	"github.com/censys/censys-sdk-go/models/operations"
	"log"
)

func main() {
    ctx := context.Background()

    s := censyssdkgo.New(
        censyssdkgo.WithOrganizationID("<id>"),
        censyssdkgo.WithSecurity(components.Security{
            PersonalAccessToken: censyssdkgo.Pointer("<YOUR_BEARER_TOKEN_HERE>"),
        }),
    )

    res, err := s.Collections.Aggregate(ctx, operations.V3CollectionsSearchAggregateRequest{
        CollectionUID: "11111111-2222-3333-4444-555555555555",
        SearchAggregateInputBody: components.SearchAggregateInputBody{
            Field: "host.services.port",
            NumberOfBuckets: 100,
            Query: "host.services.protocol=SSH",
        },
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.ResponseEnvelopeSearchAggregateResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                                        | Type                                                                                                             | Required                                                                                                         | Description                                                                                                      |
| ---------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                            | [context.Context](https://pkg.go.dev/context#Context)                                                            | :heavy_check_mark:                                                                                               | The context to use for the request.                                                                              |
| `request`                                                                                                        | [operations.V3CollectionsSearchAggregateRequest](../../models/operations/v3collectionssearchaggregaterequest.md) | :heavy_check_mark:                                                                                               | The request object to use for the request.                                                                       |
| `opts`                                                                                                           | [][operations.Option](../../models/operations/option.md)                                                         | :heavy_minus_sign:                                                                                               | The options for this request.                                                                                    |

### Response

**[*operations.V3CollectionsSearchAggregateResponse](../../models/operations/v3collectionssearchaggregateresponse.md), error**

### Errors

| Error Type                    | Status Code                   | Content Type                  |
| ----------------------------- | ----------------------------- | ----------------------------- |
| sdkerrors.AuthenticationError | 401                           | application/json              |
| sdkerrors.ErrorModel          | 400, 403, 404, 422            | application/problem+json      |
| sdkerrors.ErrorModel          | 500                           | application/problem+json      |
| sdkerrors.SDKError            | 4XX, 5XX                      | \*/\*                         |

## Search

Run a search query across a collection's assets. Reference the [documentation on Censys Query Language](https://docs.censys.com/docs/censys-query-language#/) for information about query syntax. Host services that match your search criteria will be returned in a `matched_services` object.<br><br>In a SOC environment, use this endpoint to search only within the defined scope of a collection, so triage and hunting results stay relevant instead of covering the whole internet.

### Example Usage

<!-- UsageSnippet language="go" operationID="v3-collections-search-query" method="post" path="/v3/collections/{collection_uid}/search/query" -->
```go
package main

import(
	"context"
	"github.com/censys/censys-sdk-go/models/components"
	censyssdkgo "github.com/censys/censys-sdk-go"
	"github.com/censys/censys-sdk-go/models/operations"
	"log"
)

func main() {
    ctx := context.Background()

    s := censyssdkgo.New(
        censyssdkgo.WithOrganizationID("<id>"),
        censyssdkgo.WithSecurity(components.Security{
            PersonalAccessToken: censyssdkgo.Pointer("<YOUR_BEARER_TOKEN_HERE>"),
        }),
    )

    res, err := s.Collections.Search(ctx, operations.V3CollectionsSearchQueryRequest{
        CollectionUID: "<id>",
        SearchQueryInputBody: components.SearchQueryInputBody{
            Fields: []string{
                "host.ip",
            },
            PageSize: censyssdkgo.Pointer[int64](1),
            Query: "host.services: (protocol=SSH and not port: 22)",
        },
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.ResponseEnvelopeSearchQueryResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                                | Type                                                                                                     | Required                                                                                                 | Description                                                                                              |
| -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                    | [context.Context](https://pkg.go.dev/context#Context)                                                    | :heavy_check_mark:                                                                                       | The context to use for the request.                                                                      |
| `request`                                                                                                | [operations.V3CollectionsSearchQueryRequest](../../models/operations/v3collectionssearchqueryrequest.md) | :heavy_check_mark:                                                                                       | The request object to use for the request.                                                               |
| `opts`                                                                                                   | [][operations.Option](../../models/operations/option.md)                                                 | :heavy_minus_sign:                                                                                       | The options for this request.                                                                            |

### Response

**[*operations.V3CollectionsSearchQueryResponse](../../models/operations/v3collectionssearchqueryresponse.md), error**

### Errors

| Error Type                    | Status Code                   | Content Type                  |
| ----------------------------- | ----------------------------- | ----------------------------- |
| sdkerrors.AuthenticationError | 401                           | application/json              |
| sdkerrors.ErrorModel          | 400, 403, 404, 422            | application/problem+json      |
| sdkerrors.ErrorModel          | 500                           | application/problem+json      |
| sdkerrors.SDKError            | 4XX, 5XX                      | \*/\*                         |