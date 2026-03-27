# Bemo\MediaApi

Upload images and videos for use in posts

All URIs are relative to https://api.bemo.dev, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**uploadMedia()**](MediaApi.md#uploadMedia) | **POST** /v1/media | Upload media |


## `uploadMedia()`

```php
uploadMedia($file): \Bemo\Model\UploadMedia200Response
```

Upload media

Upload an image or video file for use in posts. Files are stored on Cloudflare R2 and served via CDN.  **Supported types:** JPEG, PNG, GIF, WebP, MP4, QuickTime **Max file size:** 50 MB

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = Bemo\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Bemo\Api\MediaApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$file = '/path/to/file.txt'; // \SplFileObject | The media file to upload

try {
    $result = $apiInstance->uploadMedia($file);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling MediaApi->uploadMedia: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **file** | **\SplFileObject****\SplFileObject**| The media file to upload | |

### Return type

[**\Bemo\Model\UploadMedia200Response**](../Model/UploadMedia200Response.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: `multipart/form-data`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
