# WalletInc.Model.WTSuperUserFreezeMerchantResponse
KAN-1514: what a freeze did.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Frozen** | **bool** |  | 
**AlreadyFrozen** | **bool** | It was already frozen; this call changed nothing except signing its staff out again | 
**Purged** | **bool** | The merchant&#39;s cached record was purged, so the freeze is read at once | 
**SocketsClosed** | **double** | Open portal tabs closed on this pod at once; other pods close theirs within 30 seconds | 
**SessionsEnded** | **double** | Live sessions of the merchant&#39;s staff that were expired now (kept, not deleted); null if they could not be read | 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

