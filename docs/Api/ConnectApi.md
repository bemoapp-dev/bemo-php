# Bemo\ConnectApi

OAuth flows to connect social media platforms

All URIs are relative to https://api.bemo.dev, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**connectFacebook()**](ConnectApi.md#connectFacebook) | **GET** /v1/connect/facebook | Connect Facebook |
| [**connectInstagram()**](ConnectApi.md#connectInstagram) | **GET** /v1/connect/instagram | Connect Instagram |
| [**connectLinkedin()**](ConnectApi.md#connectLinkedin) | **GET** /v1/connect/linkedin | Connect LinkedIn |
| [**connectTiktok()**](ConnectApi.md#connectTiktok) | **GET** /v1/connect/tiktok | Connect TikTok |
| [**connectTwitter()**](ConnectApi.md#connectTwitter) | **GET** /v1/connect/twitter | Connect Twitter/X |
| [**facebookCallback()**](ConnectApi.md#facebookCallback) | **GET** /v1/connect/facebook/callback | Facebook OAuth callback |
| [**instagramCallback()**](ConnectApi.md#instagramCallback) | **GET** /v1/connect/instagram/callback | Instagram OAuth callback |
| [**linkedinCallback()**](ConnectApi.md#linkedinCallback) | **GET** /v1/connect/linkedin/callback | LinkedIn OAuth callback |
| [**tiktokCallback()**](ConnectApi.md#tiktokCallback) | **GET** /v1/connect/tiktok/callback | TikTok OAuth callback |
| [**twitterCallback()**](ConnectApi.md#twitterCallback) | **GET** /v1/connect/twitter/callback | Twitter OAuth callback |


## `connectFacebook()`

```php
connectFacebook($connected_account_id): \Bemo\Model\ConnectInstagram200Response
```

Connect Facebook

Initiates the Facebook OAuth flow. Returns an authorization URL. Connects a Facebook Page (not personal profile) for publishing.  **Scopes requested:** `pages_show_list,pages_read_engagement,pages_manage_posts,pages_manage_metadata,business_management`

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Bemo\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Bemo\Api\ConnectApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$connected_account_id = 'connected_account_id_example'; // string

try {
    $result = $apiInstance->connectFacebook($connected_account_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ConnectApi->connectFacebook: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **connected_account_id** | **string**|  | |

### Return type

[**\Bemo\Model\ConnectInstagram200Response**](../Model/ConnectInstagram200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `connectInstagram()`

```php
connectInstagram($connected_account_id): \Bemo\Model\ConnectInstagram200Response
```

Connect Instagram

Initiates the Instagram OAuth flow via Facebook. Returns an authorization URL. The user must have an Instagram Business or Creator account linked to a Facebook Page.  **Scopes requested:** `instagram_basic,instagram_content_publish,instagram_manage_comments,pages_show_list,pages_read_engagement,business_management`

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Bemo\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Bemo\Api\ConnectApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$connected_account_id = 'connected_account_id_example'; // string

try {
    $result = $apiInstance->connectInstagram($connected_account_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ConnectApi->connectInstagram: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **connected_account_id** | **string**|  | |

### Return type

[**\Bemo\Model\ConnectInstagram200Response**](../Model/ConnectInstagram200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `connectLinkedin()`

```php
connectLinkedin($connected_account_id): \Bemo\Model\ConnectInstagram200Response
```

Connect LinkedIn

Initiates the LinkedIn OAuth 2.0 flow. Returns an authorization URL.  **Scopes requested:** `openid profile email w_member_social`

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Bemo\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Bemo\Api\ConnectApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$connected_account_id = 'connected_account_id_example'; // string

try {
    $result = $apiInstance->connectLinkedin($connected_account_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ConnectApi->connectLinkedin: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **connected_account_id** | **string**|  | |

### Return type

[**\Bemo\Model\ConnectInstagram200Response**](../Model/ConnectInstagram200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `connectTiktok()`

```php
connectTiktok($connected_account_id): \Bemo\Model\ConnectInstagram200Response
```

Connect TikTok

Initiates the TikTok OAuth flow. Returns an authorization URL.  **Scopes requested:** `user.info.basic,video.publish,video.upload`

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Bemo\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Bemo\Api\ConnectApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$connected_account_id = 'connected_account_id_example'; // string

try {
    $result = $apiInstance->connectTiktok($connected_account_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ConnectApi->connectTiktok: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **connected_account_id** | **string**|  | |

### Return type

[**\Bemo\Model\ConnectInstagram200Response**](../Model/ConnectInstagram200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `connectTwitter()`

```php
connectTwitter($connected_account_id): \Bemo\Model\ConnectTwitter200Response
```

Connect Twitter/X

Initiates the Twitter OAuth 2.0 PKCE flow. Returns an authorization URL to redirect the user to Twitter for authentication. Requires a connected account to link the Twitter account to.  **Scopes requested:** `tweet.read tweet.write users.read offline.access media.write`

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Bemo\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Bemo\Api\ConnectApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$connected_account_id = 'connected_account_id_example'; // string | Connected account to link this Twitter account to

try {
    $result = $apiInstance->connectTwitter($connected_account_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ConnectApi->connectTwitter: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **connected_account_id** | **string**| Connected account to link this Twitter account to | |

### Return type

[**\Bemo\Model\ConnectTwitter200Response**](../Model/ConnectTwitter200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `facebookCallback()`

```php
facebookCallback($code, $state, $error)
```

Facebook OAuth callback

Handles the OAuth callback from Facebook. Exchanges for a long-lived user token, fetches the user's Pages, and saves the first page with its page-level access token.  **This endpoint is called by Facebook, not by your application directly.**

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new Bemo\Api\ConnectApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$code = 'code_example'; // string
$state = 'state_example'; // string
$error = 'error_example'; // string

try {
    $apiInstance->facebookCallback($code, $state, $error);
} catch (Exception $e) {
    echo 'Exception when calling ConnectApi->facebookCallback: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **code** | **string**|  | |
| **state** | **string**|  | |
| **error** | **string**|  | [optional] |

### Return type

void (empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `instagramCallback()`

```php
instagramCallback($code, $state, $error)
```

Instagram OAuth callback

Handles the OAuth callback from Instagram/Facebook. Exchanges the code for a long-lived token (60 days), finds the user's Instagram Business Account, and saves it.  **This endpoint is called by Facebook, not by your application directly.**

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new Bemo\Api\ConnectApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$code = 'code_example'; // string
$state = 'state_example'; // string
$error = 'error_example'; // string

try {
    $apiInstance->instagramCallback($code, $state, $error);
} catch (Exception $e) {
    echo 'Exception when calling ConnectApi->instagramCallback: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **code** | **string**|  | |
| **state** | **string**|  | |
| **error** | **string**|  | [optional] |

### Return type

void (empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `linkedinCallback()`

```php
linkedinCallback($code, $state, $error)
```

LinkedIn OAuth callback

Handles the OAuth callback from LinkedIn. Exchanges the code for tokens, fetches the user profile via OpenID Connect, and saves the social account.  **This endpoint is called by LinkedIn, not by your application directly.**

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new Bemo\Api\ConnectApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$code = 'code_example'; // string
$state = 'state_example'; // string
$error = 'error_example'; // string

try {
    $apiInstance->linkedinCallback($code, $state, $error);
} catch (Exception $e) {
    echo 'Exception when calling ConnectApi->linkedinCallback: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **code** | **string**|  | |
| **state** | **string**|  | |
| **error** | **string**|  | [optional] |

### Return type

void (empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `tiktokCallback()`

```php
tiktokCallback($code, $state, $error)
```

TikTok OAuth callback

Handles the OAuth callback from TikTok. Exchanges the code for tokens, fetches the user profile, and saves the social account.  **This endpoint is called by TikTok, not by your application directly.**

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new Bemo\Api\ConnectApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$code = 'code_example'; // string
$state = 'state_example'; // string
$error = 'error_example'; // string

try {
    $apiInstance->tiktokCallback($code, $state, $error);
} catch (Exception $e) {
    echo 'Exception when calling ConnectApi->tiktokCallback: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **code** | **string**|  | |
| **state** | **string**|  | |
| **error** | **string**|  | [optional] |

### Return type

void (empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `twitterCallback()`

```php
twitterCallback($code, $state, $error)
```

Twitter OAuth callback

Handles the OAuth callback from Twitter. Exchanges the authorization code for tokens, fetches the user profile, and saves the social account. Redirects to the dashboard on completion.  **This endpoint is called by Twitter, not by your application directly.**

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new Bemo\Api\ConnectApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$code = 'code_example'; // string
$state = 'state_example'; // string
$error = 'error_example'; // string

try {
    $apiInstance->twitterCallback($code, $state, $error);
} catch (Exception $e) {
    echo 'Exception when calling ConnectApi->twitterCallback: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **code** | **string**|  | |
| **state** | **string**|  | |
| **error** | **string**|  | [optional] |

### Return type

void (empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
