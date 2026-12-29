# Farlook.Sdk.Api.FarlookApi

All URIs are relative to *https://farlook.invalid*

| Method | HTTP request | Description |
|--------|--------------|-------------|
| [**AuthStatus**](FarlookApi.md#authstatus) | **GET** /v1/auth/status | Check your API key |
| [**BatchExtract**](FarlookApi.md#batchextract) | **POST** /v1/batch-extract | Extract a list of public pages |
| [**CancelJob**](FarlookApi.md#canceljob) | **POST** /v1/jobs/{id}/cancel | Cancel a job |
| [**Contents**](FarlookApi.md#contents) | **POST** /v1/contents | Read archived pages |
| [**Crawl**](FarlookApi.md#crawl) | **POST** /v1/crawl | Read a bounded set of site pages |
| [**CreateMonitor**](FarlookApi.md#createmonitor) | **POST** /v1/monitors | Schedule page or site checks |
| [**DataCall**](FarlookApi.md#datacall) | **POST** /v1/data/{platform}/{method} | Call a Farlook Data method |
| [**DataCategories**](FarlookApi.md#datacategories) | **GET** /v1/data/categories | Read Data categories |
| [**DataMethod**](FarlookApi.md#datamethod) | **GET** /v1/data/methods/{platform}/{method} | Read Data method |
| [**DataMethods**](FarlookApi.md#datamethods) | **GET** /v1/data/methods | Read Data methods |
| [**DataPlatform**](FarlookApi.md#dataplatform) | **GET** /v1/data/platforms/{platform} | Read Data platform |
| [**DataPlatforms**](FarlookApi.md#dataplatforms) | **GET** /v1/data/platforms | Read Data platforms |
| [**Extract**](FarlookApi.md#extract) | **POST** /v1/extract | Turn a page into readable content |
| [**GetMonitor**](FarlookApi.md#getmonitor) | **GET** /v1/monitors/{id} | Inspect a monitor and its pages |
| [**Job**](FarlookApi.md#job) | **GET** /v1/jobs/{id} | Get a job and its result |
| [**Jobs**](FarlookApi.md#jobs) | **GET** /v1/jobs | List background jobs |
| [**Logs**](FarlookApi.md#logs) | **GET** /v1/logs | List request logs |
| [**Map**](FarlookApi.md#map) | **POST** /v1/map | Discover page and sitemap URLs |
| [**MonitorHistory**](FarlookApi.md#monitorhistory) | **GET** /v1/monitors/{id}/history | Read change history and alert status |
| [**Monitors**](FarlookApi.md#monitors) | **GET** /v1/monitors | List workspace monitors |
| [**RegisterWebhook**](FarlookApi.md#registerwebhook) | **POST** /v1/jobs/{id}/webhook | Register a completion webhook |
| [**Research**](FarlookApi.md#research) | **POST** /v1/research | Generate a source-linked report |
| [**Rewind**](FarlookApi.md#rewind) | **POST** /v1/rewind | Inspect page history |
| [**Search**](FarlookApi.md#search) | **POST** /v1/search | Find pages across the web |
| [**StopMonitor**](FarlookApi.md#stopmonitor) | **DELETE** /v1/monitors/{id} | Stop a monitor and delete its history |
| [**Usage**](FarlookApi.md#usage) | **GET** /v1/usage | Read your workspace balance |
| [**WebhookStatus**](FarlookApi.md#webhookstatus) | **GET** /v1/jobs/{id}/webhook | Read webhook delivery status |

<a id="authstatus"></a>
# **AuthStatus**
> AuthStatus200Response AuthStatus ()

Check your API key

Verify an active workspace API key and list its permissions. Credits are null without the usage scope.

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
    public class AuthStatusExample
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
                // Check your API key
                AuthStatus200Response result = apiInstance.AuthStatus();
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling FarlookApi.AuthStatus: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the AuthStatusWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // Check your API key
    ApiResponse<AuthStatus200Response> response = apiInstance.AuthStatusWithHttpInfo();
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling FarlookApi.AuthStatusWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters
This endpoint does not need any parameter.
### Return type

[**AuthStatus200Response**](AuthStatus200Response.md)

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

<a id="contents"></a>
# **Contents**
> Contents200Response Contents (ContentsRequest contentsRequest, string? idempotencyKey = null)

Read archived pages

Read up to ten known URLs by a UTC cutoff. Normalized duplicates count once. Check statuses for missing pages. Never contacts the live site. All plans use the same credit rates. The maximum cost is reserved upfront. Missing pages are free. Local fallbacks have no AI surcharge. See usage.credits for the final cost.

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
    public class ContentsExample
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
            var contentsRequest = new ContentsRequest(); // ContentsRequest |
            var idempotencyKey = "idempotencyKey_example";  // string? | Use a unique key per logical operation and reuse it for retries with identical input. (optional)

            try
            {
                // Read archived pages
                Contents200Response result = apiInstance.Contents(contentsRequest, idempotencyKey);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling FarlookApi.Contents: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the ContentsWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // Read archived pages
    ApiResponse<Contents200Response> response = apiInstance.ContentsWithHttpInfo(contentsRequest, idempotencyKey);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling FarlookApi.ContentsWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **contentsRequest** | [**ContentsRequest**](ContentsRequest.md) |  |  |
| **idempotencyKey** | **string?** | Use a unique key per logical operation and reuse it for retries with identical input. | [optional]  |

### Return type

[**Contents200Response**](Contents200Response.md)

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

<a id="createmonitor"></a>
# **CreateMonitor**
> CreateMonitor201Response CreateMonitor (CreateMonitorRequest createMonitorRequest)

Schedule page or site checks

Create up to 10 schedules per workspace. Identical settings return the existing monitor. Failed checks are free.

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
    public class CreateMonitorExample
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
            var createMonitorRequest = new CreateMonitorRequest(); // CreateMonitorRequest |

            try
            {
                // Schedule page or site checks
                CreateMonitor201Response result = apiInstance.CreateMonitor(createMonitorRequest);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling FarlookApi.CreateMonitor: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the CreateMonitorWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // Schedule page or site checks
    ApiResponse<CreateMonitor201Response> response = apiInstance.CreateMonitorWithHttpInfo(createMonitorRequest);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling FarlookApi.CreateMonitorWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **createMonitorRequest** | [**CreateMonitorRequest**](CreateMonitorRequest.md) |  |  |

### Return type

[**CreateMonitor201Response**](CreateMonitor201Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | New schedule created |  -  |
| **400** | Invalid request |  -  |
| **401** | Missing, invalid, expired or revoked API key |  -  |
| **403** | Insufficient scope |  -  |
| **404** | Resource not found in this workspace |  -  |
| **409** | Different settings for this URL or workspace limit reached. |  -  |
| **402** | Insufficient credits |  -  |
| **429** | Workspace request or active-job limit exceeded; retry after Retry-After seconds |  -  |
| **500** | Request failed |  -  |
| **502** | Upstream service failed |  -  |
| **503** | Service not configured or temporarily unavailable; no work accepted |  -  |
| **200** | Existing schedule |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

<a id="datacall"></a>
# **DataCall**
> Dictionary&lt;string, Object&gt; DataCall (string platform, string method, Dictionary<string, Object> requestBody, string? idempotencyKey = null)

Call a Farlook Data method

Check the scope and availability in GET /v1/data/methods/{platform}/{method}. Only methods marked Available accept live requests. Start allows 50 successful Social requests per workspace per UTC month, including pages. Reuse cursors with the same input. Replays outside the permitted retention period return 409.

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
    public class DataCallExample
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
            var platform = "platform_example";  // string | Platform identifier, e.g. twitter.
            var method = "method_example";  // string | Method identifier, e.g. profile.
            var requestBody = new Dictionary<string, Object>(); // Dictionary<string, Object> |
            var idempotencyKey = "idempotencyKey_example";  // string? | Use a unique key per logical operation and reuse it for retries with identical input. (optional)

            try
            {
                // Call a Farlook Data method
                Dictionary<string, Object> result = apiInstance.DataCall(platform, method, requestBody, idempotencyKey);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling FarlookApi.DataCall: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the DataCallWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // Call a Farlook Data method
    ApiResponse<Dictionary<string, Object>> response = apiInstance.DataCallWithHttpInfo(platform, method, requestBody, idempotencyKey);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling FarlookApi.DataCallWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **platform** | **string** | Platform identifier, e.g. twitter. |  |
| **method** | **string** | Method identifier, e.g. profile. |  |
| **requestBody** | [**Dictionary&lt;string, Object&gt;**](Object.md) |  |  |
| **idempotencyKey** | **string?** | Use a unique key per logical operation and reuse it for retries with identical input. | [optional]  |

### Return type

**Dictionary<string, Object>**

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

<a id="datacategories"></a>
# **DataCategories**
> Dictionary&lt;string, Object&gt; DataCategories (string? category = null, string? platform = null, string? q = null, int? limit = null, string? cursor = null)

Read Data categories

List the categories visible to this key. Filter by category, platform or search text.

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
    public class DataCategoriesExample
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
            var category = "category_example";  // string? | Catalog category. (optional)
            var platform = "platform_example";  // string? | Catalog platform. (optional)
            var q = "q_example";  // string? | Catalog q. (optional)
            var limit = 56;  // int? | Catalog limit. (optional)
            var cursor = "cursor_example";  // string? | Catalog cursor. (optional)

            try
            {
                // Read Data categories
                Dictionary<string, Object> result = apiInstance.DataCategories(category, platform, q, limit, cursor);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling FarlookApi.DataCategories: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the DataCategoriesWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // Read Data categories
    ApiResponse<Dictionary<string, Object>> response = apiInstance.DataCategoriesWithHttpInfo(category, platform, q, limit, cursor);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling FarlookApi.DataCategoriesWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **category** | **string?** | Catalog category. | [optional]  |
| **platform** | **string?** | Catalog platform. | [optional]  |
| **q** | **string?** | Catalog q. | [optional]  |
| **limit** | **int?** | Catalog limit. | [optional]  |
| **cursor** | **string?** | Catalog cursor. | [optional]  |

### Return type

**Dictionary<string, Object>**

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

<a id="datamethod"></a>
# **DataMethod**
> Dictionary&lt;string, Object&gt; DataMethod (string platform, string method)

Read Data method

Inspect the input and output schemas, page price, limits and examples for one method.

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
    public class DataMethodExample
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
            var platform = "platform_example";  // string | Platform identifier.
            var method = "method_example";  // string | Method identifier.

            try
            {
                // Read Data method
                Dictionary<string, Object> result = apiInstance.DataMethod(platform, method);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling FarlookApi.DataMethod: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the DataMethodWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // Read Data method
    ApiResponse<Dictionary<string, Object>> response = apiInstance.DataMethodWithHttpInfo(platform, method);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling FarlookApi.DataMethodWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **platform** | **string** | Platform identifier. |  |
| **method** | **string** | Method identifier. |  |

### Return type

**Dictionary<string, Object>**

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

<a id="datamethods"></a>
# **DataMethods**
> Dictionary&lt;string, Object&gt; DataMethods (string? category = null, string? platform = null, string? q = null, int? limit = null, string? cursor = null)

Read Data methods

Browse method IDs, prices and delivery status. Planned Social schemas may change before release and have no published price. Only verified entries are available.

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
    public class DataMethodsExample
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
            var category = "category_example";  // string? | Catalog category. (optional)
            var platform = "platform_example";  // string? | Catalog platform. (optional)
            var q = "q_example";  // string? | Catalog q. (optional)
            var limit = 56;  // int? | Catalog limit. (optional)
            var cursor = "cursor_example";  // string? | Catalog cursor. (optional)

            try
            {
                // Read Data methods
                Dictionary<string, Object> result = apiInstance.DataMethods(category, platform, q, limit, cursor);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling FarlookApi.DataMethods: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the DataMethodsWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // Read Data methods
    ApiResponse<Dictionary<string, Object>> response = apiInstance.DataMethodsWithHttpInfo(category, platform, q, limit, cursor);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling FarlookApi.DataMethodsWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **category** | **string?** | Catalog category. | [optional]  |
| **platform** | **string?** | Catalog platform. | [optional]  |
| **q** | **string?** | Catalog q. | [optional]  |
| **limit** | **int?** | Catalog limit. | [optional]  |
| **cursor** | **string?** | Catalog cursor. | [optional]  |

### Return type

**Dictionary<string, Object>**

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

<a id="dataplatform"></a>
# **DataPlatform**
> Dictionary&lt;string, Object&gt; DataPlatform (string platform)

Read Data platform

Look up a platform and its category identifiers. Use the platform filter to list its methods.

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
    public class DataPlatformExample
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
            var platform = "platform_example";  // string | Platform identifier.

            try
            {
                // Read Data platform
                Dictionary<string, Object> result = apiInstance.DataPlatform(platform);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling FarlookApi.DataPlatform: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the DataPlatformWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // Read Data platform
    ApiResponse<Dictionary<string, Object>> response = apiInstance.DataPlatformWithHttpInfo(platform);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling FarlookApi.DataPlatformWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **platform** | **string** | Platform identifier. |  |

### Return type

**Dictionary<string, Object>**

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

<a id="dataplatforms"></a>
# **DataPlatforms**
> Dictionary&lt;string, Object&gt; DataPlatforms (string? category = null, string? platform = null, string? q = null, int? limit = null, string? cursor = null)

Read Data platforms

Find platforms by name or identifier.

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
    public class DataPlatformsExample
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
            var category = "category_example";  // string? | Catalog category. (optional)
            var platform = "platform_example";  // string? | Catalog platform. (optional)
            var q = "q_example";  // string? | Catalog q. (optional)
            var limit = 56;  // int? | Catalog limit. (optional)
            var cursor = "cursor_example";  // string? | Catalog cursor. (optional)

            try
            {
                // Read Data platforms
                Dictionary<string, Object> result = apiInstance.DataPlatforms(category, platform, q, limit, cursor);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling FarlookApi.DataPlatforms: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the DataPlatformsWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // Read Data platforms
    ApiResponse<Dictionary<string, Object>> response = apiInstance.DataPlatformsWithHttpInfo(category, platform, q, limit, cursor);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling FarlookApi.DataPlatformsWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **category** | **string?** | Catalog category. | [optional]  |
| **platform** | **string?** | Catalog platform. | [optional]  |
| **q** | **string?** | Catalog q. | [optional]  |
| **limit** | **int?** | Catalog limit. | [optional]  |
| **cursor** | **string?** | Catalog cursor. | [optional]  |

### Return type

**Dictionary<string, Object>**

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

<a id="extract"></a>
# **Extract**
> Extract200Response Extract (ExtractRequest extractRequest, string? idempotencyKey = null)

Turn a page into readable content

Extracts a public page or supported document, including PDFs with a text layer. A configured renderer can retry dynamic pages. Optional schema requests structured JSON after extraction. Browser actions and OCR are unavailable. Set snapshotAsOf for archive-only extraction with optional summary and highlights. All plans use the same credit rates. The maximum cost is reserved upfront. Missing pages are free. Local fallbacks have no AI surcharge. See usage.credits for the final cost.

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

<a id="getmonitor"></a>
# **GetMonitor**
> GetMonitor200Response GetMonitor (string id)

Inspect a monitor and its pages

Read the latest status, alert channels and discovered page schedules for a workspace monitor.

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
    public class GetMonitorExample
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
            var id = "id_example";  // string | Monitor ID returned by creation or listing.

            try
            {
                // Inspect a monitor and its pages
                GetMonitor200Response result = apiInstance.GetMonitor(id);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling FarlookApi.GetMonitor: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the GetMonitorWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // Inspect a monitor and its pages
    ApiResponse<GetMonitor200Response> response = apiInstance.GetMonitorWithHttpInfo(id);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling FarlookApi.GetMonitorWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **id** | **string** | Monitor ID returned by creation or listing. |  |

### Return type

[**GetMonitor200Response**](GetMonitor200Response.md)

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

<a id="monitorhistory"></a>
# **MonitorHistory**
> MonitorHistory200Response MonitorHistory (string id, int? before = null)

Read change history and alert status

Read up to 50 changes per page from the last 365 days, newest first. Use next_before for older changes.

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
    public class MonitorHistoryExample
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
            var id = "id_example";  // string | Monitor ID returned by creation or listing.
            var before = 56;  // int? | Exclusive cursor from next_before. (optional)

            try
            {
                // Read change history and alert status
                MonitorHistory200Response result = apiInstance.MonitorHistory(id, before);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling FarlookApi.MonitorHistory: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the MonitorHistoryWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // Read change history and alert status
    ApiResponse<MonitorHistory200Response> response = apiInstance.MonitorHistoryWithHttpInfo(id, before);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling FarlookApi.MonitorHistoryWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **id** | **string** | Monitor ID returned by creation or listing. |  |
| **before** | **int?** | Exclusive cursor from next_before. | [optional]  |

### Return type

[**MonitorHistory200Response**](MonitorHistory200Response.md)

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

<a id="monitors"></a>
# **Monitors**
> Monitors200Response Monitors ()

List workspace monitors

Read schedules and their latest check status, ordered by URL.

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
    public class MonitorsExample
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
                // List workspace monitors
                Monitors200Response result = apiInstance.Monitors();
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling FarlookApi.Monitors: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the MonitorsWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // List workspace monitors
    ApiResponse<Monitors200Response> response = apiInstance.MonitorsWithHttpInfo();
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling FarlookApi.MonitorsWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters
This endpoint does not need any parameter.
### Return type

[**Monitors200Response**](Monitors200Response.md)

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

Searches for up to 10 source URLs in either mode, then extracts their main text before report generation. The maximum is reserved upfront; unused credits are returned after settlement. Up to four extractions run concurrently within a 120-second source budget. Failed sources are excluded and listed in source_errors; if none succeed, the job fails and its reservation is refunded. The model receives at most 6,000 characters per successful page. evidence_type is extracted_pages. Citation identifiers are checked; this is not independent fact verification or iterative research.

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

<a id="rewind"></a>
# **Rewind**
> Rewind200Response Rewind (RewindRequest rewindRequest, string? idempotencyKey = null)

Inspect page history

Read one archived URL with snapshotAsOf. For diff add compareAsOf and formats [\"diff\"]. For recent capture dates use formats [\"timeline\"] alone. Coverage is limited to the three latest eligible collections per cutoff. All plans use the same credit rates. The maximum cost is reserved upfront. Missing pages are free. Local fallbacks have no AI surcharge. See usage.credits for the final cost.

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
    public class RewindExample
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
            var rewindRequest = new RewindRequest(); // RewindRequest |
            var idempotencyKey = "idempotencyKey_example";  // string? | Use a unique key per logical operation and reuse it for retries with identical input. (optional) 

            try
            {
                // Inspect page history
                Rewind200Response result = apiInstance.Rewind(rewindRequest, idempotencyKey);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling FarlookApi.Rewind: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the RewindWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // Inspect page history
    ApiResponse<Rewind200Response> response = apiInstance.RewindWithHttpInfo(rewindRequest, idempotencyKey);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling FarlookApi.RewindWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **rewindRequest** | [**RewindRequest**](RewindRequest.md) |  |  |
| **idempotencyKey** | **string?** | Use a unique key per logical operation and reuse it for retries with identical input. | [optional]  |

### Return type

[**Rewind200Response**](Rewind200Response.md)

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

<a id="search"></a>
# **Search**
> Search200Response Search (SearchRequest searchRequest, string? idempotencyKey = null)

Find pages across the web

Returns up to 10 ranked search results and formatted excerpts. Basic and advanced use the same backend and price.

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

<a id="stopmonitor"></a>
# **StopMonitor**
> StopMonitor200Response StopMonitor (string id)

Stop a monitor and delete its history

Permanently delete the schedule, snapshots, history and pending notifications.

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
    public class StopMonitorExample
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
            var id = "id_example";  // string | Monitor ID returned by creation or listing.

            try
            {
                // Stop a monitor and delete its history
                StopMonitor200Response result = apiInstance.StopMonitor(id);
                Debug.WriteLine(result);
            }
            catch (ApiException  e)
            {
                Debug.Print("Exception when calling FarlookApi.StopMonitor: " + e.Message);
                Debug.Print("Status Code: " + e.ErrorCode);
                Debug.Print(e.StackTrace);
            }
        }
    }
}
```

#### Using the StopMonitorWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // Stop a monitor and delete its history
    ApiResponse<StopMonitor200Response> response = apiInstance.StopMonitorWithHttpInfo(id);
    Debug.Write("Status Code: " + response.StatusCode);
    Debug.Write("Response Headers: " + response.Headers);
    Debug.Write("Response Body: " + response.Data);
}
catch (ApiException e)
{
    Debug.Print("Exception when calling FarlookApi.StopMonitorWithHttpInfo: " + e.Message);
    Debug.Print("Status Code: " + e.ErrorCode);
    Debug.Print(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **id** | **string** | Monitor ID returned by creation or listing. |  |

### Return type

[**StopMonitor200Response**](StopMonitor200Response.md)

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

