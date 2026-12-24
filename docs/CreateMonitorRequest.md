# Farlook.Sdk.Model.CreateMonitorRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Url** | **string** | Public HTTP(S) page URL. Private/reserved addresses and embedded credentials are rejected. |
**IntervalSeconds** | **int** |  | [optional] [default to 3600]
**MaxPages** | **int** | Include the starting URL. Set above 1 to discover same-origin links. | [optional] [default to 1]
**Alerts** | [**CreateMonitorRequestAlerts**](CreateMonitorRequestAlerts.md) |  | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
