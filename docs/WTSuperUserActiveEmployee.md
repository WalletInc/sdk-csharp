# WalletInc.Model.WTSuperUserActiveEmployee
KAN-1514: one admin-portal user signed in right now (an open portal tab on any API pod). Super users only.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**EmployeeID** | **string** |  | 
**FirstName** | **string** |  | [optional] 
**LastName** | **string** |  | [optional] 
**Email** | **string** |  | [optional] 
**MerchantID** | **string** |  | 
**CompanyName** | **string** |  | [optional] 
**PlanNickname** | **string** |  | [optional] 
**IsFrozen** | **bool** |  | 
**ConnectedAt** | **string** | When their oldest open portal tab connected (ISO 8601) | 
**Ip** | **string** |  | [optional] 
**Host** | **string** | The portal host the tab was opened on (wall.et or a merchant&#39;s own domain) | [optional] 
**IsWalletStaff** | **bool** | A Wallet super user (staff), who is never offered a Freeze button | 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

