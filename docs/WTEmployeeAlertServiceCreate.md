# WalletInc.Model.WTEmployeeAlertServiceCreate
An alert sent by an internal service (imex, membership). `status` rides only on the LIVE alert the portal shows as it arrives; it is not stored, so the alert list does not return it (KAN-1582).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**EmployeeID** | **string** |  | 
**Title** | **string** |  | 
**Message** | **string** |  | 
**S3Bucket** | **string** |  | [optional] 
**S3Key** | **string** |  | [optional] 
**FileSizeBytes** | **double** |  | [optional] 
**Status** | **WTEmployeeAlertStatus** |  | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

