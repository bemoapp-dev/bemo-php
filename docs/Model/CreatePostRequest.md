# CreatePostRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**connected_account_id** | **string** | Connected account that owns this post |
**content** | **string** | Post text content |
**media_items** | [**\Bemo\Model\MediaItem[]**](MediaItem.md) | Media attachments (upload via /v1/media first) | [optional]
**social_account_ids** | **string[]** | Social accounts to publish to |
**scheduled_for** | **\DateTime** | ISO 8601 datetime to schedule publishing. Omit for draft. | [optional]
**metadata** | **array<string,mixed>** |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
