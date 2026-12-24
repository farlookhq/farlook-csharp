# Farlook.Sdk.Model.ExtractRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Url** | **string** | Public HTTP(S) page URL. Private/reserved addresses and embedded credentials are rejected. | 
**Formats** | **Set&lt;ExtractRequest.FormatsEnum&gt;** | Representations returned under content. HTML is sanitized main-content HTML, not the original page. | [optional] 
**IncludeRawHtml** | **bool** | Also return the fetched, untrusted original HTML under raw_html. Never render it directly. | [optional] [default to false]
**Schema** | **Object** | Optional bounded JSON Schema (object, arrays and primitive types; no external references). | [optional] 
**SnapshotAsOf** | **string** | Latest archived version by YYYY-MM-DD at 00:00 UTC, or an exact UTC cutoff like 2025-01-01T12:00:00.000Z. No live fetch. | [optional]
**Summary** | **Dictionary&lt;string, Object&gt;** | Request a summary with true or an object. Optional bounded JSON Schema for structured results. | [optional]
**Highlights** | **Dictionary&lt;string, Object&gt;** | Request excerpts with true or an object. Set semantic to use AI. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

