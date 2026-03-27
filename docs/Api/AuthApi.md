# Bemo\AuthApi

User authentication (signup, login, token refresh)

All URIs are relative to https://api.bemo.dev, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**login()**](AuthApi.md#login) | **POST** /v1/auth/login | Log in |
| [**refreshToken()**](AuthApi.md#refreshToken) | **POST** /v1/auth/refresh | Refresh token |
| [**signup()**](AuthApi.md#signup) | **POST** /v1/auth/signup | Sign up |


## `login()`

```php
login($login_request): \Bemo\Model\Signup201Response
```

Log in

Authenticate with email and password. Returns a session with access and refresh tokens.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new Bemo\Api\AuthApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$login_request = new \Bemo\Model\LoginRequest(); // \Bemo\Model\LoginRequest

try {
    $result = $apiInstance->login($login_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AuthApi->login: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **login_request** | [**\Bemo\Model\LoginRequest**](../Model/LoginRequest.md)|  | |

### Return type

[**\Bemo\Model\Signup201Response**](../Model/Signup201Response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `refreshToken()`

```php
refreshToken($refresh_token_request): \Bemo\Model\RefreshToken200Response
```

Refresh token

Exchange a refresh token for a new session. Use this when the access token expires.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new Bemo\Api\AuthApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$refresh_token_request = new \Bemo\Model\RefreshTokenRequest(); // \Bemo\Model\RefreshTokenRequest

try {
    $result = $apiInstance->refreshToken($refresh_token_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AuthApi->refreshToken: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **refresh_token_request** | [**\Bemo\Model\RefreshTokenRequest**](../Model/RefreshTokenRequest.md)|  | |

### Return type

[**\Bemo\Model\RefreshToken200Response**](../Model/RefreshToken200Response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `signup()`

```php
signup($signup_request): \Bemo\Model\Signup201Response
```

Sign up

Create a new user account with email and password.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new Bemo\Api\AuthApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$signup_request = new \Bemo\Model\SignupRequest(); // \Bemo\Model\SignupRequest

try {
    $result = $apiInstance->signup($signup_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AuthApi->signup: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **signup_request** | [**\Bemo\Model\SignupRequest**](../Model/SignupRequest.md)|  | |

### Return type

[**\Bemo\Model\Signup201Response**](../Model/Signup201Response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
