# Farlook.Sdk.Model.Monitors200ResponseMonitorsInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** |  |
**Url** | **string** | Public HTTP(S) page URL. Private/reserved addresses and embedded credentials are rejected. |
**IntervalSeconds** | **int** |  | [default to 3600]
**MaxPages** | **int** | Include the starting URL. Set above 1 to discover same-origin links. | [default to 1]
**Channels** | **List&lt;Monitors200ResponseMonitorsInner.ChannelsEnum&gt;** |  |
**Status** | **string** |  |
**CheckedAt** | **string** |  |
**NextCheckAt** | **string** |  |
**Failures** | **int** |  |
**LastChange** | **Object** |  |

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
