# Post

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** |  | [optional]
**user_id** | **string** |  | [optional]
**connected_account_id** | **string** |  | [optional]
**content** | **string** | Post text content (max 63,206 characters) | [optional]
**media_items** | [**\Bemo\Model\MediaItem[]**](MediaItem.md) |  | [optional]
**social_accounts** | [**\Bemo\Model\SocialAccountEntry[]**](SocialAccountEntry.md) |  | [optional]
**status** | [**\Bemo\Model\PostStatus**](PostStatus.md) |  | [optional]
**scheduled_for** | **\DateTime** |  | [optional]
**published_at** | **\DateTime** |  | [optional]
**metadata** | **array<string,mixed>** |  | [optional]
**publish_attempts** | **int** |  | [optional]
**last_error** | **string** |  | [optional]
**created_at** | **\DateTime** |  | [optional]
**updated_at** | **\DateTime** |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
