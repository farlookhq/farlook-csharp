# Farlook.Sdk.Model.CrawlRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Url** | **string** | Public HTTP(S) page URL. Private/reserved addresses and embedded credentials are rejected. | 
**MaxPages** | **int** |  | [optional] [default to 10]
**Formats** | **Set&lt;CrawlRequest.FormatsEnum&gt;** | Representations returned under content. HTML is sanitized main-content HTML, not the original page. | [optional] 
**IncludeRawHtml** | **bool** | Also return the fetched, untrusted original HTML under raw_html. Never render it directly. | [optional] [default to false]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

