# Farlook.Sdk.Model.GetMonitor200ResponseMonitor

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** |  |
**Url** | **string** | Public HTTP(S) page URL. Private/reserved addresses and embedded credentials are rejected. |
**IntervalSeconds** | **int** |  | [default to 3600]
**MaxPages** | **int** | Include the starting URL. Set above 1 to discover same-origin links. | [default to 1]
**Channels** | **List&lt;GetMonitor200ResponseMonitor.ChannelsEnum&gt;** |  |
**Status** | **string** |  |
**CheckedAt** | **string** |  |
**NextCheckAt** | **string** |  |
**Failures** | **int** |  |
**LastChange** | **Object** |  |
**Pages** | [**List&lt;GetMonitor200ResponseMonitorPagesInner&gt;**](GetMonitor200ResponseMonitorPagesInner.md) | Included for site monitors. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
