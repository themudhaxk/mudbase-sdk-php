# # FileUploadResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**success** | **bool** | Whether the upload succeeded. | [optional]
**message** | **string** |  | [optional]
**file** | [**\MudbaseSDK\Model\FileMetadata**](FileMetadata.md) |  | [optional]
**files** | [**\MudbaseSDK\Model\FileMetadata[]**](FileMetadata.md) | Uploaded file metadata array. The server returns an array even for a single-file upload. Populate from the server files field; fall back to [file] when files is absent. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
