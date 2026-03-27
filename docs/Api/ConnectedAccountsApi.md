# Bemo\ConnectedAccountsApi



All URIs are relative to https://api.bemo.dev, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**createConnectedAccount()**](ConnectedAccountsApi.md#createConnectedAccount) | **POST** /v1/connected-accounts | Create connected account |
| [**deleteConnectedAccount()**](ConnectedAccountsApi.md#deleteConnectedAccount) | **DELETE** /v1/connected-accounts/{id} | Delete connected account |
| [**getConnectedAccount()**](ConnectedAccountsApi.md#getConnectedAccount) | **GET** /v1/connected-accounts/{id} | Get connected account |
| [**listConnectedAccounts()**](ConnectedAccountsApi.md#listConnectedAccounts) | **GET** /v1/connected-accounts | List connected accounts |
| [**updateConnectedAccount()**](ConnectedAccountsApi.md#updateConnectedAccount) | **PUT** /v1/connected-accounts/{id} | Update connected account |


## `createConnectedAccount()`

```php
createConnectedAccount($create_connected_account_request): \Bemo\Model\CreateConnectedAccount201Response
```

Create connected account

Create a new connected account. Connected accounts are containers that group social accounts together. The `external_id` must be unique per user.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Bemo\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Bemo\Api\ConnectedAccountsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_connected_account_request = new \Bemo\Model\CreateConnectedAccountRequest(); // \Bemo\Model\CreateConnectedAccountRequest

try {
    $result = $apiInstance->createConnectedAccount($create_connected_account_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ConnectedAccountsApi->createConnectedAccount: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **create_connected_account_request** | [**\Bemo\Model\CreateConnectedAccountRequest**](../Model/CreateConnectedAccountRequest.md)|  | |

### Return type

[**\Bemo\Model\CreateConnectedAccount201Response**](../Model/CreateConnectedAccount201Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `deleteConnectedAccount()`

```php
deleteConnectedAccount($id): \Bemo\Model\DeleteConnectedAccount200Response
```

Delete connected account

Delete a connected account and deactivate all its social accounts.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Bemo\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Bemo\Api\ConnectedAccountsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->deleteConnectedAccount($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ConnectedAccountsApi->deleteConnectedAccount: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**|  | |

### Return type

[**\Bemo\Model\DeleteConnectedAccount200Response**](../Model/DeleteConnectedAccount200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getConnectedAccount()`

```php
getConnectedAccount($id): \Bemo\Model\GetConnectedAccount200Response
```

Get connected account

Returns a single connected account with its linked social accounts.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Bemo\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Bemo\Api\ConnectedAccountsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->getConnectedAccount($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ConnectedAccountsApi->getConnectedAccount: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**|  | |

### Return type

[**\Bemo\Model\GetConnectedAccount200Response**](../Model/GetConnectedAccount200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listConnectedAccounts()`

```php
listConnectedAccounts($page, $limit): \Bemo\Model\ListConnectedAccounts200Response
```

List connected accounts

Returns a paginated list of connected accounts for the authenticated user.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Bemo\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Bemo\Api\ConnectedAccountsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$page = 1; // int | Page number (1-based)
$limit = 20; // int | Results per page

try {
    $result = $apiInstance->listConnectedAccounts($page, $limit);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ConnectedAccountsApi->listConnectedAccounts: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **page** | **int**| Page number (1-based) | [optional] [default to 1] |
| **limit** | **int**| Results per page | [optional] [default to 20] |

### Return type

[**\Bemo\Model\ListConnectedAccounts200Response**](../Model/ListConnectedAccounts200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateConnectedAccount()`

```php
updateConnectedAccount($id, $update_connected_account_request): \Bemo\Model\CreateConnectedAccount201Response
```

Update connected account

Update the label or metadata of a connected account.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Bemo\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Bemo\Api\ConnectedAccountsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$update_connected_account_request = new \Bemo\Model\UpdateConnectedAccountRequest(); // \Bemo\Model\UpdateConnectedAccountRequest

try {
    $result = $apiInstance->updateConnectedAccount($id, $update_connected_account_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ConnectedAccountsApi->updateConnectedAccount: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**|  | |
| **update_connected_account_request** | [**\Bemo\Model\UpdateConnectedAccountRequest**](../Model/UpdateConnectedAccountRequest.md)|  | |

### Return type

[**\Bemo\Model\CreateConnectedAccount201Response**](../Model/CreateConnectedAccount201Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
