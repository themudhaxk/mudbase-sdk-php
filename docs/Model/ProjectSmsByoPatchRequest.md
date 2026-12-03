# # ProjectSmsByoPatchRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**enabled** | **bool** |  | [optional]
**provider** | **string** |  | [optional]
**default_from** | **string** | Default sender. Use E.164 format for phone-number senders; alphanumeric or approved sender IDs depend on the provider&#39;s rules. | [optional]
**config** | **array<string,mixed>** | Provider credentials and options (encrypted at rest). Required keys when enabling BYO: **twilio**: &#x60;accountSid&#x60;, &#x60;authToken&#x60;. Optional &#x60;from&#x60;. **termii**: &#x60;apiKey&#x60;. Optional &#x60;from&#x60;. **africastalking**: &#x60;username&#x60;, &#x60;apiKey&#x60;. Optional &#x60;from&#x60;. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
