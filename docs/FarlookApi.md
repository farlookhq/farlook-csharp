# Farlook.Sdk.Api.FarlookApi

All URIs are relative to *https://farlook.invalid*

| Method | HTTP request | Description |
|--------|--------------|-------------|
| [**BatchExtract**](FarlookApi.md#batchextract) | **POST** /v1/batch-extract | Extract a list of public pages |
| [**CancelJob**](FarlookApi.md#canceljob) | **POST** /v1/jobs/{id}/cancel | Cancel a job |
| [**Crawl**](FarlookApi.md#crawl) | **POST** /v1/crawl | Read a bounded set of site pages |
| [**Extract**](FarlookApi.md#extract) | **POST** /v1/extract | Turn a page into readable content |
| [**Job**](FarlookApi.md#job) | **GET** /v1/jobs/{id} | Get a job and its result |
| [**Jobs**](FarlookApi.md#jobs) | **GET** /v1/jobs | List background jobs |
| [**Logs**](FarlookApi.md#logs) | **GET** /v1/logs | List request logs |
| [**Map**](FarlookApi.md#map) | **POST** /v1/map | Discover page and sitemap URLs |
| [**RegisterWebhook**](FarlookApi.md#registerwebhook) | **POST** /v1/jobs/{id}/webhook | Register a completion webhook |
| [**Research**](FarlookApi.md#research) | **POST** /v1/research | Generate a source-linked report |
| [**Search**](FarlookApi.md#search) | **POST** /v1/search | Find pages across the web |
| [**Usage**](FarlookApi.md#usage) | **GET** /v1/usage | Read your workspace balance |
| [**WebhookStatus**](FarlookApi.md#webhookstatus) | **GET** /v1/jobs/{id}/webhook | Read webhook delivery status |

<a id="batchextract"></a>
# **BatchExtract**
> Map202Response BatchExtract (BatchExtractRequest batchExtractRequest, string? idempotencyKey = null)

Extract a list of public pages

Creates a background job for up to 20 unique public URLs. Returns successful pages and individual failures; poll the job for results.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using System.Net.Http;
using Farlook.Sdk.Api;
using Farlook.Sdk.Client;
using Farlook.Sdk.Model;

namespace Example
{
    public class BatchExtractExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://farlook.invalid";
            // Configure Bearer token for authorization: bearerAuth
            config.AccessToken = "YOUR_BEARER_TOKEN";

            // create instances of HttpClient, HttpClientHandler to be reused later with different Api classes
            HttpClient httpClient = new HttpClient();
            HttpClientHandler httpClientHandler = new HttpClientHandler();
            var apiInstance = new FarlookApi(httpClient, config, httpClientHandler);
            var batchExtractRequest = new BatchExtractRequest(); // BatchExtractRequest | 
            var idempotencyKey = "idempotencyKey_example";  // string? | Use a unique key per logical operation and reuse it for retries with identical input. (optional) 

            try
            {
                // Extract a list of public pages
                Map202Response result = apiInstance.BatchExtract(batchExtractRequest, idempotencyKey);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling FarlookApi.BatchExtract: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the BatchExtractWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // Extract a list of public pages
    ApiResponse<Map202Response> response = apiInstance.BatchExtractWithHttpInfo(batchExtractRequest, idempotencyKey);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling FarlookApi.BatchExtractWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **batchExtractRequest** | [**BatchExtractRequest**](BatchExtractRequest.md) |  |  |
| **idempotencyKey** | **string?** | Use a unique key per logical operation and reuse it for retries with identical input. | [optional]  |

### Return type

[**Map202Response**](Map202Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **202** | Job accepted |  -  |
| **400** | Invalid request |  -  |
| **401** | Missing, invalid, expired or revoked API key |  -  |
| **403** | Insufficient scope |  -  |
| **404** | Resource not found in this workspace |  -  |
| **409** | Idempotency conflict |  -  |
| **402** | Insufficient credits |  -  |
| **429** | Workspace request or active-job limit exceeded; retry after Retry-After seconds |  -  |
| **500** | Request failed |  -  |
| **502** | Upstream service failed |  -  |
| **503** | Service not configured or temporarily unavailable; no work accepted |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

<a id="canceljob"></a>
# **CancelJob**
> CancelJob200Response CancelJob (string id)

Cancel a job

Cancels a pending or running job and refunds its reservation when the transition succeeds. An in-flight upstream call may finish, but its result is discarded. Terminal jobs cannot be cancelled.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using System.Net.Http;
using Farlook.Sdk.Api;
using Farlook.Sdk.Client;
using Farlook.Sdk.Model;

namespace Example
{
    public class CancelJobExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://farlook.invalid";
            // Configure Bearer token for authorization: bearerAuth
            config.AccessToken = "YOUR_BEARER_TOKEN";

            // create instances of HttpClient, HttpClientHandler to be reused later with different Api classes
            HttpClient httpClient = new HttpClient();
            HttpClientHandler httpClientHandler = new HttpClientHandler();
            var apiInstance = new FarlookApi(httpClient, config, httpClientHandler);
            var id = "id_example";  // string | Job ID returned by map, crawl, batch extract or research.

            try
            {
                // Cancel a job
                CancelJob200Response result = apiInstance.CancelJob(id);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling FarlookApi.CancelJob: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the CancelJobWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // Cancel a job
    ApiResponse<CancelJob200Response> response = apiInstance.CancelJobWithHttpInfo(id);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling FarlookApi.CancelJobWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **id** | **string** | Job ID returned by map, crawl, batch extract or research. |  |

### Return type

[**CancelJob200Response**](CancelJob200Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Success |  -  |
| **400** | Invalid request |  -  |
| **401** | Missing, invalid, expired or revoked API key |  -  |
| **403** | Insufficient scope |  -  |
| **404** | Resource not found in this workspace |  -  |
| **409** | Idempotency conflict |  -  |
| **402** | Insufficient credits |  -  |
| **429** | Workspace request or active-job limit exceeded; retry after Retry-After seconds |  -  |
| **500** | Request failed |  -  |
| **502** | Upstream service failed |  -  |
| **503** | Service not configured or temporarily unavailable; no work accepted |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

<a id="crawl"></a>
# **Crawl**
> Map202Response Crawl (CrawlRequest crawlRequest, string? idempotencyKey = null)

Read a bounded set of site pages

Follows same-origin links, deduplicates URLs and keeps successful pages when others fail. max_pages limits attempted pages, not guaranteed successes. Stops starting pages after 120 seconds; an in-flight fetch can finish later. Cancellation is checked between pages.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using System.Net.Http;
using Farlook.Sdk.Api;
using Farlook.Sdk.Client;
using Farlook.Sdk.Model;

namespace Example
{
    public class CrawlExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://farlook.invalid";
            // Configure Bearer token for authorization: bearerAuth
            config.AccessToken = "YOUR_BEARER_TOKEN";

            // create instances of HttpClient, HttpClientHandler to be reused later with different Api classes
            HttpClient httpClient = new HttpClient();
            HttpClientHandler httpClientHandler = new HttpClientHandler();
            var apiInstance = new FarlookApi(httpClient, config, httpClientHandler);
            var crawlRequest = new CrawlRequest(); // CrawlRequest | 
            var idempotencyKey = "idempotencyKey_example";  // string? | Use a unique key per logical operation and reuse it for retries with identical input. (optional) 

            try
            {
                // Read a bounded set of site pages
                Map202Response result = apiInstance.Crawl(crawlRequest, idempotencyKey);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling FarlookApi.Crawl: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the CrawlWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // Read a bounded set of site pages
    ApiResponse<Map202Response> response = apiInstance.CrawlWithHttpInfo(crawlRequest, idempotencyKey);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling FarlookApi.CrawlWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **crawlRequest** | [**CrawlRequest**](CrawlRequest.md) |  |  |
| **idempotencyKey** | **string?** | Use a unique key per logical operation and reuse it for retries with identical input. | [optional]  |

### Return type

[**Map202Response**](Map202Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **202** | Job accepted |  -  |
| **400** | Invalid request |  -  |
| **401** | Missing, invalid, expired or revoked API key |  -  |
| **403** | Insufficient scope |  -  |
| **404** | Resource not found in this workspace |  -  |
| **409** | Idempotency conflict |  -  |
| **402** | Insufficient credits |  -  |
| **429** | Workspace request or active-job limit exceeded; retry after Retry-After seconds |  -  |
| **500** | Request failed |  -  |
| **502** | Upstream service failed |  -  |
| **503** | Service not configured or temporarily unavailable; no work accepted |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

<a id="extract"></a>
# **Extract**
> Extract200Response Extract (ExtractRequest extractRequest, string? idempotencyKey = null)

Turn a page into readable content

Fetches one public HTML page and extracts its main content. Optional schema requests structured JSON from the configured model. No JavaScript rendering, browser interactions, PDF/OCR or external-provider fallback.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using System.Net.Http;
using Farlook.Sdk.Api;
using Farlook.Sdk.Client;
using Farlook.Sdk.Model;

namespace Example
{
    public class ExtractExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://farlook.invalid";
            // Configure Bearer token for authorization: bearerAuth
            config.AccessToken = "YOUR_BEARER_TOKEN";

            // create instances of HttpClient, HttpClientHandler to be reused later with different Api classes
            HttpClient httpClient = new HttpClient();
            HttpClientHandler httpClientHandler = new HttpClientHandler();
            var apiInstance = new FarlookApi(httpClient, config, httpClientHandler);
            var extractRequest = new ExtractRequest(); // ExtractRequest | 
            var idempotencyKey = "idempotencyKey_example";  // string? | Use a unique key per logical operation and reuse it for retries with identical input. (optional) 

            try
            {
                // Turn a page into readable content
                Extract200Response result = apiInstance.Extract(extractRequest, idempotencyKey);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling FarlookApi.Extract: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the ExtractWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // Turn a page into readable content
    ApiResponse<Extract200Response> response = apiInstance.ExtractWithHttpInfo(extractRequest, idempotencyKey);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling FarlookApi.ExtractWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **extractRequest** | [**ExtractRequest**](ExtractRequest.md) |  |  |
| **idempotencyKey** | **string?** | Use a unique key per logical operation and reuse it for retries with identical input. | [optional]  |

### Return type

[**Extract200Response**](Extract200Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Success |  -  |
| **400** | Invalid request |  -  |
| **401** | Missing, invalid, expired or revoked API key |  -  |
| **403** | Insufficient scope |  -  |
| **404** | Resource not found in this workspace |  -  |
| **409** | Idempotency conflict |  -  |
| **402** | Insufficient credits |  -  |
| **429** | Workspace request or active-job limit exceeded; retry after Retry-After seconds |  -  |
| **500** | Request failed |  -  |
| **502** | Upstream service failed |  -  |
| **503** | Service not configured or temporarily unavailable; no work accepted |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

<a id="job"></a>
# **Job**
> Map202Response Job (string id)

Get a job and its result

Poll this endpoint until status is succeeded, failed or cancelled. The result field appears after success.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using System.Net.Http;
using Farlook.Sdk.Api;
using Farlook.Sdk.Client;
using Farlook.Sdk.Model;

namespace Example
{
    public class JobExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://farlook.invalid";
            // Configure Bearer token for authorization: bearerAuth
            config.AccessToken = "YOUR_BEARER_TOKEN";

            // create instances of HttpClient, HttpClientHandler to be reused later with different Api classes
            HttpClient httpClient = new HttpClient();
            HttpClientHandler httpClientHandler = new HttpClientHandler();
            var apiInstance = new FarlookApi(httpClient, config, httpClientHandler);
            var id = "id_example";  // string | Job ID returned by map, crawl, batch extract or research.

            try
            {
                // Get a job and its result
                Map202Response result = apiInstance.Job(id);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling FarlookApi.Job: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the JobWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // Get a job and its result
    ApiResponse<Map202Response> response = apiInstance.JobWithHttpInfo(id);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling FarlookApi.JobWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **id** | **string** | Job ID returned by map, crawl, batch extract or research. |  |

### Return type

[**Map202Response**](Map202Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Success |  -  |
| **400** | Invalid request |  -  |
| **401** | Missing, invalid, expired or revoked API key |  -  |
| **403** | Insufficient scope |  -  |
| **404** | Resource not found in this workspace |  -  |
| **409** | Idempotency conflict |  -  |
| **402** | Insufficient credits |  -  |
| **429** | Workspace request or active-job limit exceeded; retry after Retry-After seconds |  -  |
| **500** | Request failed |  -  |
| **502** | Upstream service failed |  -  |
| **503** | Service not configured or temporarily unavailable; no work accepted |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

<a id="jobs"></a>
# **Jobs**
> Jobs200Response Jobs (int? limit = null, string? cursor = null, string? type = null, string? status = null)

List background jobs

Lists jobs belonging to the API key’s workspace, newest first.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using System.Net.Http;
using Farlook.Sdk.Api;
using Farlook.Sdk.Client;
using Farlook.Sdk.Model;

namespace Example
{
    public class JobsExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://farlook.invalid";
            // Configure Bearer token for authorization: bearerAuth
            config.AccessToken = "YOUR_BEARER_TOKEN";

            // create instances of HttpClient, HttpClientHandler to be reused later with different Api classes
            HttpClient httpClient = new HttpClient();
            HttpClientHandler httpClientHandler = new HttpClientHandler();
            var apiInstance = new FarlookApi(httpClient, config, httpClientHandler);
            var limit = 50;  // int? | Page size. (optional)  (default to 50)
            var cursor = "cursor_example";  // string? | Use next_cursor from the previous response. Newest records first. (optional) 
            var type = "map";  // string? | Filter by operation. (optional) 
            var status = "pending";  // string? | Filter by job status. (optional) 

            try
            {
                // List background jobs
                Jobs200Response result = apiInstance.Jobs(limit, cursor, type, status);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling FarlookApi.Jobs: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the JobsWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // List background jobs
    ApiResponse<Jobs200Response> response = apiInstance.JobsWithHttpInfo(limit, cursor, type, status);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling FarlookApi.JobsWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **limit** | **int?** | Page size. | [optional] [default to 50] |
| **cursor** | **string?** | Use next_cursor from the previous response. Newest records first. | [optional]  |
| **type** | **string?** | Filter by operation. | [optional]  |
| **status** | **string?** | Filter by job status. | [optional]  |

### Return type

[**Jobs200Response**](Jobs200Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Success |  -  |
| **400** | Invalid request |  -  |
| **401** | Missing, invalid, expired or revoked API key |  -  |
| **403** | Insufficient scope |  -  |
| **404** | Resource not found in this workspace |  -  |
| **409** | Idempotency conflict |  -  |
| **402** | Insufficient credits |  -  |
| **429** | Workspace request or active-job limit exceeded; retry after Retry-After seconds |  -  |
| **500** | Request failed |  -  |
| **502** | Upstream service failed |  -  |
| **503** | Service not configured or temporarily unavailable; no work accepted |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

<a id="logs"></a>
# **Logs**
> Logs200Response Logs (int? limit = null, string? cursor = null, string? operation = null, int? statusCode = null)

List request logs

Returns workspace request records, newest first. Paginate using next_cursor.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using System.Net.Http;
using Farlook.Sdk.Api;
using Farlook.Sdk.Client;
using Farlook.Sdk.Model;

namespace Example
{
    public class LogsExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://farlook.invalid";
            // Configure Bearer token for authorization: bearerAuth
            config.AccessToken = "YOUR_BEARER_TOKEN";

            // create instances of HttpClient, HttpClientHandler to be reused later with different Api classes
            HttpClient httpClient = new HttpClient();
            HttpClientHandler httpClientHandler = new HttpClientHandler();
            var apiInstance = new FarlookApi(httpClient, config, httpClientHandler);
            var limit = 50;  // int? | Page size. (optional)  (default to 50)
            var cursor = "cursor_example";  // string? | Use next_cursor from the previous response. Newest records first. (optional) 
            var operation = "search_basic";  // string? | Filter by billed operation. (optional) 
            var statusCode = 56;  // int? | Filter by HTTP status. (optional) 

            try
            {
                // List request logs
                Logs200Response result = apiInstance.Logs(limit, cursor, operation, statusCode);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling FarlookApi.Logs: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the LogsWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // List request logs
    ApiResponse<Logs200Response> response = apiInstance.LogsWithHttpInfo(limit, cursor, operation, statusCode);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling FarlookApi.LogsWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **limit** | **int?** | Page size. | [optional] [default to 50] |
| **cursor** | **string?** | Use next_cursor from the previous response. Newest records first. | [optional]  |
| **operation** | **string?** | Filter by billed operation. | [optional]  |
| **statusCode** | **int?** | Filter by HTTP status. | [optional]  |

### Return type

[**Logs200Response**](Logs200Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Success |  -  |
| **400** | Invalid request |  -  |
| **401** | Missing, invalid, expired or revoked API key |  -  |
| **403** | Insufficient scope |  -  |
| **404** | Resource not found in this workspace |  -  |
| **409** | Idempotency conflict |  -  |
| **402** | Insufficient credits |  -  |
| **429** | Workspace request or active-job limit exceeded; retry after Retry-After seconds |  -  |
| **500** | Request failed |  -  |
| **502** | Upstream service failed |  -  |
| **503** | Service not configured or temporarily unavailable; no work accepted |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

<a id="map"></a>
# **Map**
> Map202Response Map (MapRequest mapRequest, string? idempotencyKey = null)

Discover page and sitemap URLs

Discovers page links and same-origin sitemap URLs, including robots.txt directives and nested sitemaps. Accepts a page or sitemap URL. Returns at most 500 URLs; processes at most 5 sitemap documents and 8 total fetches within 45 seconds. Page links can include external URLs; sitemap fetches stay on the exact origin. Results are bounded, not a guaranteed complete site inventory.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using System.Net.Http;
using Farlook.Sdk.Api;
using Farlook.Sdk.Client;
using Farlook.Sdk.Model;

namespace Example
{
    public class MapExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://farlook.invalid";
            // Configure Bearer token for authorization: bearerAuth
            config.AccessToken = "YOUR_BEARER_TOKEN";

            // create instances of HttpClient, HttpClientHandler to be reused later with different Api classes
            HttpClient httpClient = new HttpClient();
            HttpClientHandler httpClientHandler = new HttpClientHandler();
            var apiInstance = new FarlookApi(httpClient, config, httpClientHandler);
            var mapRequest = new MapRequest(); // MapRequest | 
            var idempotencyKey = "idempotencyKey_example";  // string? | Use a unique key per logical operation and reuse it for retries with identical input. (optional) 

            try
            {
                // Discover page and sitemap URLs
                Map202Response result = apiInstance.Map(mapRequest, idempotencyKey);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling FarlookApi.Map: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the MapWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // Discover page and sitemap URLs
    ApiResponse<Map202Response> response = apiInstance.MapWithHttpInfo(mapRequest, idempotencyKey);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling FarlookApi.MapWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **mapRequest** | [**MapRequest**](MapRequest.md) |  |  |
| **idempotencyKey** | **string?** | Use a unique key per logical operation and reuse it for retries with identical input. | [optional]  |

### Return type

[**Map202Response**](Map202Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **202** | Job accepted |  -  |
| **400** | Invalid request |  -  |
| **401** | Missing, invalid, expired or revoked API key |  -  |
| **403** | Insufficient scope |  -  |
| **404** | Resource not found in this workspace |  -  |
| **409** | Idempotency conflict |  -  |
| **402** | Insufficient credits |  -  |
| **429** | Workspace request or active-job limit exceeded; retry after Retry-After seconds |  -  |
| **500** | Request failed |  -  |
| **502** | Upstream service failed |  -  |
| **503** | Service not configured or temporarily unavailable; no work accepted |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

<a id="registerwebhook"></a>
# **RegisterWebhook**
> WebhookStatus200Response RegisterWebhook (string id, RegisterWebhookRequest registerWebhookRequest, string? idempotencyKey = null)

Register a completion webhook

Register one public HTTPS callback per job. A terminal job is delivered with a signed status notification, with up to five attempts.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using System.Net.Http;
using Farlook.Sdk.Api;
using Farlook.Sdk.Client;
using Farlook.Sdk.Model;

namespace Example
{
    public class RegisterWebhookExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://farlook.invalid";
            // Configure Bearer token for authorization: bearerAuth
            config.AccessToken = "YOUR_BEARER_TOKEN";

            // create instances of HttpClient, HttpClientHandler to be reused later with different Api classes
            HttpClient httpClient = new HttpClient();
            HttpClientHandler httpClientHandler = new HttpClientHandler();
            var apiInstance = new FarlookApi(httpClient, config, httpClientHandler);
            var id = "id_example";  // string | Job ID returned by map, crawl, batch extract or research.
            var registerWebhookRequest = new RegisterWebhookRequest(); // RegisterWebhookRequest | 
            var idempotencyKey = "idempotencyKey_example";  // string? | Use a unique key per logical operation and reuse it for retries with identical input. (optional) 

            try
            {
                // Register a completion webhook
                WebhookStatus200Response result = apiInstance.RegisterWebhook(id, registerWebhookRequest, idempotencyKey);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling FarlookApi.RegisterWebhook: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the RegisterWebhookWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // Register a completion webhook
    ApiResponse<WebhookStatus200Response> response = apiInstance.RegisterWebhookWithHttpInfo(id, registerWebhookRequest, idempotencyKey);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling FarlookApi.RegisterWebhookWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **id** | **string** | Job ID returned by map, crawl, batch extract or research. |  |
| **registerWebhookRequest** | [**RegisterWebhookRequest**](RegisterWebhookRequest.md) |  |  |
| **idempotencyKey** | **string?** | Use a unique key per logical operation and reuse it for retries with identical input. | [optional]  |

### Return type

[**WebhookStatus200Response**](WebhookStatus200Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Success |  -  |
| **400** | Invalid request |  -  |
| **401** | Missing, invalid, expired or revoked API key |  -  |
| **403** | Insufficient scope |  -  |
| **404** | Resource not found in this workspace |  -  |
| **409** | Idempotency conflict |  -  |
| **402** | Insufficient credits |  -  |
| **429** | Workspace request or active-job limit exceeded; retry after Retry-After seconds |  -  |
| **500** | Request failed |  -  |
| **502** | Upstream service failed |  -  |
| **503** | Service not configured or temporarily unavailable; no work accepted |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

<a id="research"></a>
# **Research**
> Map202Response Research (ResearchRequest researchRequest, string? idempotencyKey = null)

Generate a source-linked report

Searches for up to 10 source URLs for mini or 20 for pro, then extracts their main text before report generation. The maximum is reserved upfront; unused credits are returned after settlement. Up to four extractions run concurrently within a 120-second source budget. Failed sources are excluded and listed in source_errors; if none succeed, the job fails and its reservation is refunded. The model receives at most 6,000 characters per successful page. evidence_type is extracted_pages. Citation identifiers are checked; this is not independent fact verification or iterative research.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using System.Net.Http;
using Farlook.Sdk.Api;
using Farlook.Sdk.Client;
using Farlook.Sdk.Model;

namespace Example
{
    public class ResearchExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://farlook.invalid";
            // Configure Bearer token for authorization: bearerAuth
            config.AccessToken = "YOUR_BEARER_TOKEN";

            // create instances of HttpClient, HttpClientHandler to be reused later with different Api classes
            HttpClient httpClient = new HttpClient();
            HttpClientHandler httpClientHandler = new HttpClientHandler();
            var apiInstance = new FarlookApi(httpClient, config, httpClientHandler);
            var researchRequest = new ResearchRequest(); // ResearchRequest | 
            var idempotencyKey = "idempotencyKey_example";  // string? | Use a unique key per logical operation and reuse it for retries with identical input. (optional) 

            try
            {
                // Generate a source-linked report
                Map202Response result = apiInstance.Research(researchRequest, idempotencyKey);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling FarlookApi.Research: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the ResearchWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // Generate a source-linked report
    ApiResponse<Map202Response> response = apiInstance.ResearchWithHttpInfo(researchRequest, idempotencyKey);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling FarlookApi.ResearchWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **researchRequest** | [**ResearchRequest**](ResearchRequest.md) |  |  |
| **idempotencyKey** | **string?** | Use a unique key per logical operation and reuse it for retries with identical input. | [optional]  |

### Return type

[**Map202Response**](Map202Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **202** | Job accepted |  -  |
| **400** | Invalid request |  -  |
| **401** | Missing, invalid, expired or revoked API key |  -  |
| **403** | Insufficient scope |  -  |
| **404** | Resource not found in this workspace |  -  |
| **409** | Idempotency conflict |  -  |
| **402** | Insufficient credits |  -  |
| **429** | Workspace request or active-job limit exceeded; retry after Retry-After seconds |  -  |
| **500** | Request failed |  -  |
| **502** | Upstream service failed |  -  |
| **503** | Service not configured or temporarily unavailable; no work accepted |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

<a id="search"></a>
# **Search**
> Search200Response Search (SearchRequest searchRequest, string? idempotencyKey = null)

Find pages across the web

Returns ranked search results and formatted search excerpts. Basic and advanced use the same backend. Requested results are billed in blocks of ten.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using System.Net.Http;
using Farlook.Sdk.Api;
using Farlook.Sdk.Client;
using Farlook.Sdk.Model;

namespace Example
{
    public class SearchExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://farlook.invalid";
            // Configure Bearer token for authorization: bearerAuth
            config.AccessToken = "YOUR_BEARER_TOKEN";

            // create instances of HttpClient, HttpClientHandler to be reused later with different Api classes
            HttpClient httpClient = new HttpClient();
            HttpClientHandler httpClientHandler = new HttpClientHandler();
            var apiInstance = new FarlookApi(httpClient, config, httpClientHandler);
            var searchRequest = new SearchRequest(); // SearchRequest | 
            var idempotencyKey = "idempotencyKey_example";  // string? | Use a unique key per logical operation and reuse it for retries with identical input. (optional) 

            try
            {
                // Find pages across the web
                Search200Response result = apiInstance.Search(searchRequest, idempotencyKey);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling FarlookApi.Search: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the SearchWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // Find pages across the web
    ApiResponse<Search200Response> response = apiInstance.SearchWithHttpInfo(searchRequest, idempotencyKey);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling FarlookApi.SearchWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **searchRequest** | [**SearchRequest**](SearchRequest.md) |  |  |
| **idempotencyKey** | **string?** | Use a unique key per logical operation and reuse it for retries with identical input. | [optional]  |

### Return type

[**Search200Response**](Search200Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Success |  -  |
| **400** | Invalid request |  -  |
| **401** | Missing, invalid, expired or revoked API key |  -  |
| **403** | Insufficient scope |  -  |
| **404** | Resource not found in this workspace |  -  |
| **409** | Idempotency conflict |  -  |
| **402** | Insufficient credits |  -  |
| **429** | Workspace request or active-job limit exceeded; retry after Retry-After seconds |  -  |
| **500** | Request failed |  -  |
| **502** | Upstream service failed |  -  |
| **503** | Service not configured or temporarily unavailable; no work accepted |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

<a id="usage"></a>
# **Usage**
> Usage200Response Usage ()

Read your workspace balance

Returns the current credit balance, plan and USD balance in integer cents. The workspace is determined by the API key.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using System.Net.Http;
using Farlook.Sdk.Api;
using Farlook.Sdk.Client;
using Farlook.Sdk.Model;

namespace Example
{
    public class UsageExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://farlook.invalid";
            // Configure Bearer token for authorization: bearerAuth
            config.AccessToken = "YOUR_BEARER_TOKEN";

            // create instances of HttpClient, HttpClientHandler to be reused later with different Api classes
            HttpClient httpClient = new HttpClient();
            HttpClientHandler httpClientHandler = new HttpClientHandler();
            var apiInstance = new FarlookApi(httpClient, config, httpClientHandler);

            try
            {
                // Read your workspace balance
                Usage200Response result = apiInstance.Usage();
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling FarlookApi.Usage: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the UsageWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // Read your workspace balance
    ApiResponse<Usage200Response> response = apiInstance.UsageWithHttpInfo();
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling FarlookApi.UsageWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters
This endpoint does not need any parameter.
### Return type

[**Usage200Response**](Usage200Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Success |  -  |
| **400** | Invalid request |  -  |
| **401** | Missing, invalid, expired or revoked API key |  -  |
| **403** | Insufficient scope |  -  |
| **404** | Resource not found in this workspace |  -  |
| **409** | Idempotency conflict |  -  |
| **402** | Insufficient credits |  -  |
| **429** | Workspace request or active-job limit exceeded; retry after Retry-After seconds |  -  |
| **500** | Request failed |  -  |
| **502** | Upstream service failed |  -  |
| **503** | Service not configured or temporarily unavailable; no work accepted |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

<a id="webhookstatus"></a>
# **WebhookStatus**
> WebhookStatus200Response WebhookStatus (string id)

Read webhook delivery status

Read attempts and delivery status for a job in your workspace.

### Example
```csharp
using System.Collections.Generic;
using System.Diagnostics;
using System.Net.Http;
using Farlook.Sdk.Api;
using Farlook.Sdk.Client;
using Farlook.Sdk.Model;

namespace Example
{
    public class WebhookStatusExample
    {
        public static void Main()
        {
            Configuration config = new Configuration();
            config.BasePath = "https://farlook.invalid";
            // Configure Bearer token for authorization: bearerAuth
            config.AccessToken = "YOUR_BEARER_TOKEN";

            // create instances of HttpClient, HttpClientHandler to be reused later with different Api classes
            HttpClient httpClient = new HttpClient();
            HttpClientHandler httpClientHandler = new HttpClientHandler();
            var apiInstance = new FarlookApi(httpClient, config, httpClientHandler);
            var id = "id_example";  // string | Job ID returned by map, crawl, batch extract or research.

            try
            {
                // Read webhook delivery status
                WebhookStatus200Response result = apiInstance.WebhookStatus(id);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling FarlookApi.WebhookStatus: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the WebhookStatusWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // Read webhook delivery status
    ApiResponse<WebhookStatus200Response> response = apiInstance.WebhookStatusWithHttpInfo(id);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling FarlookApi.WebhookStatusWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **id** | **string** | Job ID returned by map, crawl, batch extract or research. |  |

### Return type

[**WebhookStatus200Response**](WebhookStatus200Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Success |  -  |
| **400** | Invalid request |  -  |
| **401** | Missing, invalid, expired or revoked API key |  -  |
| **403** | Insufficient scope |  -  |
| **404** | Resource not found in this workspace |  -  |
| **409** | Idempotency conflict |  -  |
| **402** | Insufficient credits |  -  |
| **429** | Workspace request or active-job limit exceeded; retry after Retry-After seconds |  -  |
| **500** | Request failed |  -  |
| **502** | Upstream service failed |  -  |
| **503** | Service not configured or temporarily unavailable; no work accepted |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

