# Farlook.Sdk.Model.ContentsRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Ids** | **List&lt;string&gt;** |  |
**Text** | **bool** |  | [optional] [default to true]
**SnapshotAsOf** | **string** | Latest archived version by YYYY-MM-DD at 00:00 UTC, or an exact UTC cutoff like 2025-01-01T12:00:00.000Z. No live fetch. |
**Summary** | **Dictionary&lt;string, Object&gt;** | Request a summary with true or an object. Optional bounded JSON Schema for structured results. | [optional]
**Highlights** | **Dictionary&lt;string, Object&gt;** | Request excerpts with true or an object. Set semantic to use AI. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
