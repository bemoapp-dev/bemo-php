# Bemo\SocialAccountsApi



All URIs are relative to https://api.bemo.dev, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**disconnectSocialAccount()**](SocialAccountsApi.md#disconnectSocialAccount) | **DELETE** /v1/social-accounts/{id} | Disconnect social account |
| [**listSocialAccounts()**](SocialAccountsApi.md#listSocialAccounts) | **GET** /v1/social-accounts | List social accounts |


## `disconnectSocialAccount()`

```php
disconnectSocialAccount($id): \Bemo\Model\DisconnectSocialAccount200Response
```

Disconnect social account

Soft-deletes a social account by setting it as inactive. The account can no longer be used for publishing.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Bemo\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Bemo\Api\SocialAccountsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->disconnectSocialAccount($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling SocialAccountsApi->disconnectSocialAccount: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**|  | |

### Return type

[**\Bemo\Model\DisconnectSocialAccount200Response**](../Model/DisconnectSocialAccount200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listSocialAccounts()`

```php
listSocialAccounts($connected_account_id): \Bemo\Model\ListSocialAccounts200Response
```

List social accounts

Returns all active social accounts. Optionally filter by connected account.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Bemo\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Bemo\Api\SocialAccountsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$connected_account_id = 'connected_account_id_example'; // string | Filter by connected account ID

try {
    $result = $apiInstance->listSocialAccounts($connected_account_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling SocialAccountsApi->listSocialAccounts: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **connected_account_id** | **string**| Filter by connected account ID | [optional] |

### Return type

[**\Bemo\Model\ListSocialAccounts200Response**](../Model/ListSocialAccounts200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
