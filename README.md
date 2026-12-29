<p align="center">
  <a href="https://farlook.dev"><img src="banner.png" width="100%" alt="Farlook for C#"></a>
</p>

<p align="center">
  <strong>.NET 8</strong> &nbsp;·&nbsp; <a href="#install">Quickstart</a> &nbsp;·&nbsp; <a href="docs/FarlookApi.md">Client reference</a> &nbsp;·&nbsp; <a href="https://farlook.dev/docs/search">API docs</a> &nbsp;·&nbsp; <a href="https://github.com/farlookhq/farlook-csharp/releases">Releases</a> &nbsp;·&nbsp; <a href="https://farlook.dev/docs/sdks">All SDKs</a>
</p>

With Farlook, you can find and read web pages in C# without writing a scraper for each site.

- Search the web and get links with short excerpts.
- Turn a page into Markdown or extract specific fields as JSON.
- Read up to 20 URLs in one background job.
- Compare two archived versions of a pricing page.
- Generate a research report with links to the sources.

## Install

Run this in your .NET project directory:

```bash
dotnet add package Farlook.Sdk
```

## Connect your workspace

For the examples below, create a [workspace key](https://farlook.dev/dashboard/keys) with `usage` access. Set these variables on your server:

```bash
export FARLOOK_BASE_URL="https://farlook.dev"
export FARLOOK_API_KEY="your-workspace-key"
```

> [!TIP]
> Use the origin without `/v1`. Keep the key out of browser bundles, mobile apps and source control.

## Read your balance

Run this first to verify authentication. **Cost: 0 credits.**

```csharp
using System;

var config = new Farlook.Sdk.Client.Configuration {
    BasePath = Environment.GetEnvironmentVariable("FARLOOK_BASE_URL"),
    AccessToken = Environment.GetEnvironmentVariable("FARLOOK_API_KEY")
};
using var api = new Farlook.Sdk.Api.FarlookApi(config);
Console.WriteLine(api.Usage().Credits);
```

## What you can build

| Task | C# methods | Returns |
| :--- | :--- | :--- |
| [Find relevant pages](https://farlook.dev/docs/search) | `Search` | Ranked results and excerpts |
| [Read one page](https://farlook.dev/docs/extract) | `Extract` | Markdown, text, HTML or structured JSON |
| [Compare past versions](https://farlook.dev/docs/rewind) | `Rewind` | Timeline, archived page or diff |
| [Read archived pages](https://farlook.dev/docs/contents) | `Contents` | Text and per-URL status for up to 10 URLs |
| [Discover URLs](https://farlook.dev/docs/map) | `Map` | Background job |
| [Read multiple pages](https://farlook.dev/docs/crawl) | `Crawl` · `BatchExtract` | Background job |
| [Write a sourced report](https://farlook.dev/docs/research) | `Research` | Background job |
| [Manage jobs](https://farlook.dev/docs/async-jobs) | `Jobs` · `Job` · `CancelJob` | Status, results or cancellation |
| [Track delivery](https://farlook.dev/docs/register-webhook) | `RegisterWebhook` · `WebhookStatus` | Webhook delivery status |
| [Check usage](https://farlook.dev/docs/usage) | `Usage` · `Logs` | Balance and request history |

## Farlook Data

See the client reference for `DataCategories`, `DataPlatforms`, `DataPlatform`, `DataMethods`, `DataMethod`, `DataCall`. Pass platform and method separately, with the method input as a JSON object.

The [catalog](https://farlook.dev/docs/data) is free to read and filtered by your key's
permissions (for example `social`). Inspect `available`, `price` and `input_schema`
before calling a method. Each call returns one page and may spend credits.
For the next page, keep the input, add `cursor` from `pagination.next_cursor` and
use a new idempotency key. Reuse a key only for retries of identical input.
Catalog cursors belong to the original list and filters.

## Read a past version

With the `extract` scope, pass `snapshotAsOf` (for example, `2025-01-01`) to
`Extract` to read the latest available capture at or before 00:00 UTC
on that date. If there's no capture, Farlook won't fetch the live page.
Each timeline or returned page costs 1 credit. A comparison costs 2 credits.
Generated summaries and semantic highlights together add at most 1 credit per page.

## From request to report

```mermaid
flowchart LR
    A["Research"] --> B["job.id"]
    B --> C["Job"]
    C -->|pending| C
    C -->|succeeded| D["job.result"]
    C -->|failed or cancelled| E["Stop"]
```

Save the job ID and use a key with the `jobs` scope. Wait between checks or
[register a webhook](https://farlook.dev/docs/register-webhook) to receive the result.
The same pattern applies to map, crawl and batch extraction.

<details>
<summary><strong>Troubleshooting and safe retries</strong></summary>

| HTTP | What to check |
| --- | --- |
| `401` / `403` | Verify the key is active and has the [required scope](https://farlook.dev/docs/authentication). |
| `402` | Check the workspace balance and [credit costs](https://farlook.dev/docs/credits). |
| `429` | Wait for `Retry-After` before retrying. |

For retries of the same submission, reuse its `Idempotency-Key` and keep the payload identical.
Use a fresh key for a new submission. [Error reference](https://farlook.dev/docs/errors)

</details>

<p align="center">
  <a href="https://farlook.dev">Farlook</a> · <a href="https://farlook.dev/pricing">Pricing</a> · <a href="https://github.com/farlookhq/farlook-csharp/issues">Report an issue</a> · <a href="https://github.com/farlookhq">More integrations</a>
</p>
