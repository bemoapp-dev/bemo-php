# Bemo

Social media scheduling and publishing API. Connect social accounts, create posts,
schedule publishing across Twitter, Instagram, Facebook, TikTok, and LinkedIn from a single API.

**Base URL:** `https://api.bemo.dev`


For more information, please visit [https://bemo.dev](https://bemo.dev).

## Installation & Usage

### Requirements

PHP 8.1 and later.

### Composer

To install the bindings via [Composer](https://getcomposer.org/), add the following to `composer.json`:

```json
{
  "repositories": [
    {
      "type": "vcs",
      "url": "https://github.com/GIT_USER_ID/GIT_REPO_ID.git"
    }
  ],
  "require": {
    "GIT_USER_ID/GIT_REPO_ID": "*@dev"
  }
}
```

Then run `composer install`

### Manual Installation

Download the files and include `autoload.php`:

```php
<?php
require_once('/path/to/Bemo/vendor/autoload.php');
```

## Getting Started

Please follow the [installation procedure](#installation--usage) and then run the following:

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



// Configure Bearer authorization: bearerAuth
$config = Bemo\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Bemo\Api\APIKeysApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_api_key_request = new \Bemo\Model\CreateApiKeyRequest(); // \Bemo\Model\CreateApiKeyRequest

try {
    $result = $apiInstance->createApiKey($create_api_key_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling APIKeysApi->createApiKey: ', $e->getMessage(), PHP_EOL;
}

```

## API Endpoints

All URIs are relative to *https://api.bemo.dev*

Class | Method | HTTP request | Description
------------ | ------------- | ------------- | -------------
*APIKeysApi* | [**createApiKey**](docs/Api/APIKeysApi.md#createapikey) | **POST** /v1/api-keys | Create API key
*APIKeysApi* | [**listApiKeys**](docs/Api/APIKeysApi.md#listapikeys) | **GET** /v1/api-keys | List API keys
*APIKeysApi* | [**revokeApiKey**](docs/Api/APIKeysApi.md#revokeapikey) | **DELETE** /v1/api-keys/{id} | Revoke API key
*AuthApi* | [**login**](docs/Api/AuthApi.md#login) | **POST** /v1/auth/login | Log in
*AuthApi* | [**refreshToken**](docs/Api/AuthApi.md#refreshtoken) | **POST** /v1/auth/refresh | Refresh token
*AuthApi* | [**signup**](docs/Api/AuthApi.md#signup) | **POST** /v1/auth/signup | Sign up
*ConnectApi* | [**connectFacebook**](docs/Api/ConnectApi.md#connectfacebook) | **GET** /v1/connect/facebook | Connect Facebook
*ConnectApi* | [**connectInstagram**](docs/Api/ConnectApi.md#connectinstagram) | **GET** /v1/connect/instagram | Connect Instagram
*ConnectApi* | [**connectLinkedin**](docs/Api/ConnectApi.md#connectlinkedin) | **GET** /v1/connect/linkedin | Connect LinkedIn
*ConnectApi* | [**connectTiktok**](docs/Api/ConnectApi.md#connecttiktok) | **GET** /v1/connect/tiktok | Connect TikTok
*ConnectApi* | [**connectTwitter**](docs/Api/ConnectApi.md#connecttwitter) | **GET** /v1/connect/twitter | Connect Twitter/X
*ConnectApi* | [**facebookCallback**](docs/Api/ConnectApi.md#facebookcallback) | **GET** /v1/connect/facebook/callback | Facebook OAuth callback
*ConnectApi* | [**instagramCallback**](docs/Api/ConnectApi.md#instagramcallback) | **GET** /v1/connect/instagram/callback | Instagram OAuth callback
*ConnectApi* | [**linkedinCallback**](docs/Api/ConnectApi.md#linkedincallback) | **GET** /v1/connect/linkedin/callback | LinkedIn OAuth callback
*ConnectApi* | [**tiktokCallback**](docs/Api/ConnectApi.md#tiktokcallback) | **GET** /v1/connect/tiktok/callback | TikTok OAuth callback
*ConnectApi* | [**twitterCallback**](docs/Api/ConnectApi.md#twittercallback) | **GET** /v1/connect/twitter/callback | Twitter OAuth callback
*ConnectedAccountsApi* | [**createConnectedAccount**](docs/Api/ConnectedAccountsApi.md#createconnectedaccount) | **POST** /v1/connected-accounts | Create connected account
*ConnectedAccountsApi* | [**deleteConnectedAccount**](docs/Api/ConnectedAccountsApi.md#deleteconnectedaccount) | **DELETE** /v1/connected-accounts/{id} | Delete connected account
*ConnectedAccountsApi* | [**getConnectedAccount**](docs/Api/ConnectedAccountsApi.md#getconnectedaccount) | **GET** /v1/connected-accounts/{id} | Get connected account
*ConnectedAccountsApi* | [**listConnectedAccounts**](docs/Api/ConnectedAccountsApi.md#listconnectedaccounts) | **GET** /v1/connected-accounts | List connected accounts
*ConnectedAccountsApi* | [**updateConnectedAccount**](docs/Api/ConnectedAccountsApi.md#updateconnectedaccount) | **PUT** /v1/connected-accounts/{id} | Update connected account
*GeneralApi* | [**getHealth**](docs/Api/GeneralApi.md#gethealth) | **GET** /health | Health check
*GeneralApi* | [**getRoot**](docs/Api/GeneralApi.md#getroot) | **GET** / | API info
*MediaApi* | [**uploadMedia**](docs/Api/MediaApi.md#uploadmedia) | **POST** /v1/media | Upload media
*PostsApi* | [**createPost**](docs/Api/PostsApi.md#createpost) | **POST** /v1/posts | Create post
*PostsApi* | [**deletePost**](docs/Api/PostsApi.md#deletepost) | **DELETE** /v1/posts/{id} | Delete post
*PostsApi* | [**getPost**](docs/Api/PostsApi.md#getpost) | **GET** /v1/posts/{id} | Get post
*PostsApi* | [**listPosts**](docs/Api/PostsApi.md#listposts) | **GET** /v1/posts | List posts
*PostsApi* | [**publishPost**](docs/Api/PostsApi.md#publishpost) | **POST** /v1/posts/{id}/publish | Publish post now
*PostsApi* | [**updatePost**](docs/Api/PostsApi.md#updatepost) | **PUT** /v1/posts/{id} | Update post
*SocialAccountsApi* | [**disconnectSocialAccount**](docs/Api/SocialAccountsApi.md#disconnectsocialaccount) | **DELETE** /v1/social-accounts/{id} | Disconnect social account
*SocialAccountsApi* | [**listSocialAccounts**](docs/Api/SocialAccountsApi.md#listsocialaccounts) | **GET** /v1/social-accounts | List social accounts
*WebhooksApi* | [**createWebhook**](docs/Api/WebhooksApi.md#createwebhook) | **POST** /v1/webhooks | Create webhook
*WebhooksApi* | [**deleteWebhook**](docs/Api/WebhooksApi.md#deletewebhook) | **DELETE** /v1/webhooks/{id} | Delete webhook
*WebhooksApi* | [**listWebhooks**](docs/Api/WebhooksApi.md#listwebhooks) | **GET** /v1/webhooks | List webhooks

## Models

- [ApiKey](docs/Model/ApiKey.md)
- [ApiKeyCreated](docs/Model/ApiKeyCreated.md)
- [ApiKeyScope](docs/Model/ApiKeyScope.md)
- [ConnectInstagram200Response](docs/Model/ConnectInstagram200Response.md)
- [ConnectTwitter200Response](docs/Model/ConnectTwitter200Response.md)
- [ConnectedAccount](docs/Model/ConnectedAccount.md)
- [ConnectedAccountWithSocials](docs/Model/ConnectedAccountWithSocials.md)
- [CreateApiKey201Response](docs/Model/CreateApiKey201Response.md)
- [CreateApiKeyRequest](docs/Model/CreateApiKeyRequest.md)
- [CreateConnectedAccount201Response](docs/Model/CreateConnectedAccount201Response.md)
- [CreateConnectedAccountRequest](docs/Model/CreateConnectedAccountRequest.md)
- [CreatePost201Response](docs/Model/CreatePost201Response.md)
- [CreatePostRequest](docs/Model/CreatePostRequest.md)
- [CreateWebhook201Response](docs/Model/CreateWebhook201Response.md)
- [CreateWebhookRequest](docs/Model/CreateWebhookRequest.md)
- [DeleteConnectedAccount200Response](docs/Model/DeleteConnectedAccount200Response.md)
- [DeletePost200Response](docs/Model/DeletePost200Response.md)
- [DeleteWebhook200Response](docs/Model/DeleteWebhook200Response.md)
- [DisconnectSocialAccount200Response](docs/Model/DisconnectSocialAccount200Response.md)
- [Error](docs/Model/Error.md)
- [GetConnectedAccount200Response](docs/Model/GetConnectedAccount200Response.md)
- [GetHealth200Response](docs/Model/GetHealth200Response.md)
- [GetRoot200Response](docs/Model/GetRoot200Response.md)
- [ListApiKeys200Response](docs/Model/ListApiKeys200Response.md)
- [ListConnectedAccounts200Response](docs/Model/ListConnectedAccounts200Response.md)
- [ListPosts200Response](docs/Model/ListPosts200Response.md)
- [ListSocialAccounts200Response](docs/Model/ListSocialAccounts200Response.md)
- [ListWebhooks200Response](docs/Model/ListWebhooks200Response.md)
- [LoginRequest](docs/Model/LoginRequest.md)
- [MediaItem](docs/Model/MediaItem.md)
- [MediaType](docs/Model/MediaType.md)
- [Pagination](docs/Model/Pagination.md)
- [Plan](docs/Model/Plan.md)
- [Platform](docs/Model/Platform.md)
- [PlatformPostStatus](docs/Model/PlatformPostStatus.md)
- [Post](docs/Model/Post.md)
- [PostStatus](docs/Model/PostStatus.md)
- [PublishPost200Response](docs/Model/PublishPost200Response.md)
- [RefreshToken200Response](docs/Model/RefreshToken200Response.md)
- [RefreshTokenRequest](docs/Model/RefreshTokenRequest.md)
- [RevokeApiKey200Response](docs/Model/RevokeApiKey200Response.md)
- [Session](docs/Model/Session.md)
- [Signup201Response](docs/Model/Signup201Response.md)
- [SignupRequest](docs/Model/SignupRequest.md)
- [SocialAccount](docs/Model/SocialAccount.md)
- [SocialAccountEntry](docs/Model/SocialAccountEntry.md)
- [UpdateConnectedAccountRequest](docs/Model/UpdateConnectedAccountRequest.md)
- [UpdatePostRequest](docs/Model/UpdatePostRequest.md)
- [UploadMedia200Response](docs/Model/UploadMedia200Response.md)
- [UploadedMedia](docs/Model/UploadedMedia.md)
- [User](docs/Model/User.md)
- [Webhook](docs/Model/Webhook.md)
- [WebhookCreated](docs/Model/WebhookCreated.md)
- [WebhookEventType](docs/Model/WebhookEventType.md)

## Authorization

Authentication schemes defined for the API:
### bearerAuth

- **Type**: Bearer authentication

## Tests

To run the tests, use:

```bash
composer install
vendor/bin/phpunit
```

## Author



## About this package

This PHP package is automatically generated by the [OpenAPI Generator](https://openapi-generator.tech) project:

- API version: `1.0.0`
    - Package version: `1.0.0`
    - Generator version: `7.21.0`
- Build package: `org.openapitools.codegen.languages.PhpClientCodegen`
