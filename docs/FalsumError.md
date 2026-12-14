# WalletInc.Model.FalsumError
The error interface that consists of detailed info about why the validation has failed

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Message** | **string** |  | 
**Fields** | [**List&lt;FalsumField&gt;**](FalsumField.md) |  | 
**MfaChallenge** | **string** | Two-factor sign-in only: the single-use challenge to send to &#x60;POST /authentication/login/mfa&#x60; with the code | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

