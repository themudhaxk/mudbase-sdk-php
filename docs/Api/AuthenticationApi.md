# MudbaseSDK\AuthenticationApi

User authentication and authorization

All URIs are relative to https://cloud.mudbase.dev, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**acceptInvite()**](AuthenticationApi.md#acceptInvite) | **POST** /api/auth/accept-invite | Accept organization invitation |
| [**confirmLocalPasswordResetWithOtp()**](AuthenticationApi.md#confirmLocalPasswordResetWithOtp) | **POST** /api/auth/local/password-reset/confirm | Confirm password reset with OTP (project-based) |
| [**convertAnonymousAccount()**](AuthenticationApi.md#convertAnonymousAccount) | **POST** /api/auth/anonymous/convert | Convert anonymous account to full account |
| [**createAnonymousSession()**](AuthenticationApi.md#createAnonymousSession) | **POST** /api/auth/anonymous | Create anonymous session |
| [**getAvailableOAuthProviders()**](AuthenticationApi.md#getAvailableOAuthProviders) | **GET** /api/auth/oauth/providers/available | Get all available OAuth providers |
| [**getLocalSession()**](AuthenticationApi.md#getLocalSession) | **GET** /api/auth/local/session | Get current session (project-based) |
| [**initiateOAuth()**](AuthenticationApi.md#initiateOAuth) | **GET** /api/auth/oauth/{provider}/{projectId} | Initiate OAuth authentication |
| [**loginLocalUser()**](AuthenticationApi.md#loginLocalUser) | **POST** /api/auth/local/login | Login user (project-based) |
| [**logoutLocalUser()**](AuthenticationApi.md#logoutLocalUser) | **POST** /api/auth/local/logout | Logout user (project-based) |
| [**oauthCallback()**](AuthenticationApi.md#oauthCallback) | **GET** /api/auth/oauth/callback/{provider} | OAuth callback handler (project-based) |
| [**registerLocalUser()**](AuthenticationApi.md#registerLocalUser) | **POST** /api/auth/local/register | Register new user (project-based) |
| [**requestLocalPasswordReset()**](AuthenticationApi.md#requestLocalPasswordReset) | **POST** /api/auth/local/password-reset | Request password reset (project-based, OTP) |
| [**resetLocalPassword()**](AuthenticationApi.md#resetLocalPassword) | **POST** /api/auth/local/password-reset/{token} | Reset password with token (project-based, legacy) |
| [**sendMagicLink()**](AuthenticationApi.md#sendMagicLink) | **POST** /api/auth/magic-link/send | Send magic link |
| [**sendOTP()**](AuthenticationApi.md#sendOTP) | **POST** /api/auth/otp/send | Send OTP code |
| [**verifyMagicLink()**](AuthenticationApi.md#verifyMagicLink) | **POST** /api/auth/magic-link/verify | Verify magic link |
| [**verifyOTP()**](AuthenticationApi.md#verifyOTP) | **POST** /api/auth/otp/verify | Verify OTP code |


## `acceptInvite()`

```php
acceptInvite($accept_invite_request): \MudbaseSDK\Model\AcceptInvite201Response
```

Accept organization invitation

Accept an organization invitation using the token from the invite email link (e.g. `/invite/{token}?orgId=...`). Creates a new user with the invited email and adds them to the organization with the invited role. Returns a JWT and user so the client can log the user in immediately. No authentication required.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new MudbaseSDK\Api\AuthenticationApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$accept_invite_request = {"token":"a1b2c3d4e5f6...","password":"SecurePass123!","firstName":"Jane","lastName":"Doe"}; // \MudbaseSDK\Model\AcceptInviteRequest

try {
    $result = $apiInstance->acceptInvite($accept_invite_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AuthenticationApi->acceptInvite: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **accept_invite_request** | [**\MudbaseSDK\Model\AcceptInviteRequest**](../Model/AcceptInviteRequest.md)|  | |

### Return type

[**\MudbaseSDK\Model\AcceptInvite201Response**](../Model/AcceptInvite201Response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `confirmLocalPasswordResetWithOtp()`

```php
confirmLocalPasswordResetWithOtp($confirm_local_password_reset_with_otp_request): \MudbaseSDK\Model\MessageResponse
```

Confirm password reset with OTP (project-based)

Set new password using the OTP sent to the user's email. Call after POST /api/auth/local/password-reset with projectId. Rate limited (OTP limit). If the user's email was not yet verified, it is marked as verified upon successful reset.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new MudbaseSDK\Api\AuthenticationApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$confirm_local_password_reset_with_otp_request = {"email":"user@example.com","projectId":"65f1a2b3c4d5e6f7a8b9c0d1","otp":"123456","newPassword":"NewSecurePass123!"}; // \MudbaseSDK\Model\ConfirmLocalPasswordResetWithOtpRequest

try {
    $result = $apiInstance->confirmLocalPasswordResetWithOtp($confirm_local_password_reset_with_otp_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AuthenticationApi->confirmLocalPasswordResetWithOtp: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **confirm_local_password_reset_with_otp_request** | [**\MudbaseSDK\Model\ConfirmLocalPasswordResetWithOtpRequest**](../Model/ConfirmLocalPasswordResetWithOtpRequest.md)|  | |

### Return type

[**\MudbaseSDK\Model\MessageResponse**](../Model/MessageResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `convertAnonymousAccount()`

```php
convertAnonymousAccount($convert_anonymous_account_request): \MudbaseSDK\Model\ConvertAnonymousAccount200Response
```

Convert anonymous account to full account

Convert an anonymous user session to a full authenticated account. Preserves user data. Requires JWT Bearer token authentication. Both OrgBearerAuth and ProjectBearerAuth are supported (they use the same JWT token format). API keys are not supported for this endpoint.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer (JWT) authorization: OrgBearerAuth
$config = MudbaseSDK\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');

// Configure Bearer (JWT) authorization: ProjectBearerAuth
$config = MudbaseSDK\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new MudbaseSDK\Api\AuthenticationApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$convert_anonymous_account_request = {"email":"user@example.com","password":"SecurePassword123!","firstName":"John","lastName":"Doe"}; // \MudbaseSDK\Model\ConvertAnonymousAccountRequest

try {
    $result = $apiInstance->convertAnonymousAccount($convert_anonymous_account_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AuthenticationApi->convertAnonymousAccount: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **convert_anonymous_account_request** | [**\MudbaseSDK\Model\ConvertAnonymousAccountRequest**](../Model/ConvertAnonymousAccountRequest.md)|  | |

### Return type

[**\MudbaseSDK\Model\ConvertAnonymousAccount200Response**](../Model/ConvertAnonymousAccount200Response.md)

### Authorization

[OrgBearerAuth](../../README.md#OrgBearerAuth), [ProjectBearerAuth](../../README.md#ProjectBearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `createAnonymousSession()`

```php
createAnonymousSession($create_anonymous_session_request): \MudbaseSDK\Model\CreateAnonymousSession200Response
```

Create anonymous session

Create an anonymous user session for guest access. Users can later convert to full accounts.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new MudbaseSDK\Api\AuthenticationApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$create_anonymous_session_request = {"projectId":"65f1a2b3c4d5e6f7a8b9c0d1","deviceId":"device-uuid-123"}; // \MudbaseSDK\Model\CreateAnonymousSessionRequest

try {
    $result = $apiInstance->createAnonymousSession($create_anonymous_session_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AuthenticationApi->createAnonymousSession: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **create_anonymous_session_request** | [**\MudbaseSDK\Model\CreateAnonymousSessionRequest**](../Model/CreateAnonymousSessionRequest.md)|  | [optional] |

### Return type

[**\MudbaseSDK\Model\CreateAnonymousSession200Response**](../Model/CreateAnonymousSession200Response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getAvailableOAuthProviders()`

```php
getAvailableOAuthProviders(): \MudbaseSDK\Model\GetAvailableOAuthProviders200Response
```

Get all available OAuth providers

Returns a list of all supported OAuth providers with their configuration details

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new MudbaseSDK\Api\AuthenticationApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);

try {
    $result = $apiInstance->getAvailableOAuthProviders();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AuthenticationApi->getAvailableOAuthProviders: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**\MudbaseSDK\Model\GetAvailableOAuthProviders200Response**](../Model/GetAvailableOAuthProviders200Response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getLocalSession()`

```php
getLocalSession($project_id): \MudbaseSDK\Model\GetLocalSession200Response
```

Get current session (project-based)

Get the current authenticated user session (project-based). Requires JWT Bearer token authentication. Both OrgBearerAuth and ProjectBearerAuth are supported (they use the same JWT token format). API keys are not supported for this endpoint.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer (JWT) authorization: OrgBearerAuth
$config = MudbaseSDK\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');

// Configure Bearer (JWT) authorization: ProjectBearerAuth
$config = MudbaseSDK\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new MudbaseSDK\Api\AuthenticationApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$project_id = 'project_id_example'; // string

try {
    $result = $apiInstance->getLocalSession($project_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AuthenticationApi->getLocalSession: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **project_id** | **string**|  | [optional] |

### Return type

[**\MudbaseSDK\Model\GetLocalSession200Response**](../Model/GetLocalSession200Response.md)

### Authorization

[OrgBearerAuth](../../README.md#OrgBearerAuth), [ProjectBearerAuth](../../README.md#ProjectBearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `initiateOAuth()`

```php
initiateOAuth($provider, $project_id, $redirect_url)
```

Initiate OAuth authentication

Initiates OAuth authentication flow for a specified provider and project. The OAuth provider must be configured and enabled for the project first. Returns an HTTP 302 redirect to the OAuth provider's consent screen. Note: Swagger \"Try it out\" may show \"Failed to fetch\" for this endpoint due to browser CORS restrictions on cross-origin redirects. Use top-level browser navigation or curl to test.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new MudbaseSDK\Api\AuthenticationApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$provider = google; // string
$project_id = 65f1a2b3c4d5e6f7a8b9c0d1; // string
$redirect_url = https://client.app/auth/callback; // string | The URL to redirect to after authentication. Must be pre-registered in project settings.

try {
    $apiInstance->initiateOAuth($provider, $project_id, $redirect_url);
} catch (Exception $e) {
    echo 'Exception when calling AuthenticationApi->initiateOAuth: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **provider** | **string**|  | |
| **project_id** | **string**|  | |
| **redirect_url** | **string**| The URL to redirect to after authentication. Must be pre-registered in project settings. | [optional] |

### Return type

void (empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `loginLocalUser()`

```php
loginLocalUser($login_local_user_request): \MudbaseSDK\Model\LoginLocalUser200Response
```

Login user (project-based)

When the project has **requireEmailVerification** enabled and the user has not verified their email, returns 403 with code **EMAIL_VERIFICATION_REQUIRED** (user must verify email first, then login again).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new MudbaseSDK\Api\AuthenticationApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$login_local_user_request = {"email":"sarah.chen@example.com","password":"SecurePass123!","projectId":"65f1a2b3c4d5e6f7a8b9c0d1"}; // \MudbaseSDK\Model\LoginLocalUserRequest

try {
    $result = $apiInstance->loginLocalUser($login_local_user_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AuthenticationApi->loginLocalUser: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **login_local_user_request** | [**\MudbaseSDK\Model\LoginLocalUserRequest**](../Model/LoginLocalUserRequest.md)|  | |

### Return type

[**\MudbaseSDK\Model\LoginLocalUser200Response**](../Model/LoginLocalUser200Response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `logoutLocalUser()`

```php
logoutLocalUser(): \MudbaseSDK\Model\MessageResponse
```

Logout user (project-based)

Logout the current authenticated user session (project-based). Requires JWT Bearer token authentication. Both OrgBearerAuth and ProjectBearerAuth are supported (they use the same JWT token format). API keys are not supported for this endpoint.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer (JWT) authorization: OrgBearerAuth
$config = MudbaseSDK\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');

// Configure Bearer (JWT) authorization: ProjectBearerAuth
$config = MudbaseSDK\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new MudbaseSDK\Api\AuthenticationApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->logoutLocalUser();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AuthenticationApi->logoutLocalUser: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**\MudbaseSDK\Model\MessageResponse**](../Model/MessageResponse.md)

### Authorization

[OrgBearerAuth](../../README.md#OrgBearerAuth), [ProjectBearerAuth](../../README.md#ProjectBearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `oauthCallback()`

```php
oauthCallback($provider)
```

OAuth callback handler (project-based)

Handles OAuth callback for project-based authentication. This route must be matched before /api/auth/oauth/{provider}/{projectId}. Redirects to frontend with query params token, refreshToken, and expiresIn.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new MudbaseSDK\Api\AuthenticationApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$provider = 'provider_example'; // string

try {
    $apiInstance->oauthCallback($provider);
} catch (Exception $e) {
    echo 'Exception when calling AuthenticationApi->oauthCallback: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **provider** | **string**|  | |

### Return type

void (empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `registerLocalUser()`

```php
registerLocalUser($register_local_user_request): \MudbaseSDK\Model\RegisterLocalUser201Response
```

Register new user (project-based)

When the project has **requireEmailVerification** enabled (default), the response is 201 with **requireVerification: true** and **no token**; the user must verify their email then sign in via login. When email verification is disabled, a token and refreshToken are returned.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new MudbaseSDK\Api\AuthenticationApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$register_local_user_request = {"email":"sarah.chen@example.com","password":"SecurePass123!","firstName":"Sarah","lastName":"Chen","projectId":"65f1a2b3c4d5e6f7a8b9c0d1"}; // \MudbaseSDK\Model\RegisterLocalUserRequest

try {
    $result = $apiInstance->registerLocalUser($register_local_user_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AuthenticationApi->registerLocalUser: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **register_local_user_request** | [**\MudbaseSDK\Model\RegisterLocalUserRequest**](../Model/RegisterLocalUserRequest.md)|  | |

### Return type

[**\MudbaseSDK\Model\RegisterLocalUser201Response**](../Model/RegisterLocalUser201Response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `requestLocalPasswordReset()`

```php
requestLocalPasswordReset($request_local_password_reset_request): \MudbaseSDK\Model\MessageResponse
```

Request password reset (project-based, OTP)

When projectId is provided, sends a 6-digit OTP to the user's email (project-based reset uses OTP, not link). When projectId is omitted, sends a token link (org/platform local account). Rate limited.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new MudbaseSDK\Api\AuthenticationApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$request_local_password_reset_request = {"email":"user@example.com","projectId":"65f1a2b3c4d5e6f7a8b9c0d1"}; // \MudbaseSDK\Model\RequestLocalPasswordResetRequest

try {
    $result = $apiInstance->requestLocalPasswordReset($request_local_password_reset_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AuthenticationApi->requestLocalPasswordReset: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **request_local_password_reset_request** | [**\MudbaseSDK\Model\RequestLocalPasswordResetRequest**](../Model/RequestLocalPasswordResetRequest.md)|  | |

### Return type

[**\MudbaseSDK\Model\MessageResponse**](../Model/MessageResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `resetLocalPassword()`

```php
resetLocalPassword($token, $reset_local_password_request): \MudbaseSDK\Model\MessageResponse
```

Reset password with token (project-based, legacy)

Legacy token-based completion. Prefer OTP flow: use POST .../password-reset/confirm with the OTP sent to email for project-based resets.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new MudbaseSDK\Api\AuthenticationApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$token = 'token_example'; // string
$reset_local_password_request = {"password":"NewSecurePass123!","projectId":"65f1a2b3c4d5e6f7a8b9c0d1"}; // \MudbaseSDK\Model\ResetLocalPasswordRequest

try {
    $result = $apiInstance->resetLocalPassword($token, $reset_local_password_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AuthenticationApi->resetLocalPassword: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **token** | **string**|  | |
| **reset_local_password_request** | [**\MudbaseSDK\Model\ResetLocalPasswordRequest**](../Model/ResetLocalPasswordRequest.md)|  | |

### Return type

[**\MudbaseSDK\Model\MessageResponse**](../Model/MessageResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `sendMagicLink()`

```php
sendMagicLink($magic_link_request): \MudbaseSDK\Model\MessageResponse
```

Send magic link

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new MudbaseSDK\Api\AuthenticationApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$magic_link_request = {"email":"user@example.com","projectId":"65f1a2b3c4d5e6f7a8b9c0d1","redirectUrl":"https://app.example.com/auth/callback"}; // \MudbaseSDK\Model\MagicLinkRequest

try {
    $result = $apiInstance->sendMagicLink($magic_link_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AuthenticationApi->sendMagicLink: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **magic_link_request** | [**\MudbaseSDK\Model\MagicLinkRequest**](../Model/MagicLinkRequest.md)|  | |

### Return type

[**\MudbaseSDK\Model\MessageResponse**](../Model/MessageResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `sendOTP()`

```php
sendOTP($otp_send_request): \MudbaseSDK\Model\MessageResponse
```

Send OTP code

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new MudbaseSDK\Api\AuthenticationApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$otp_send_request = {"email":"user@example.com","projectId":"65f1a2b3c4d5e6f7a8b9c0d1","method":"email"}; // \MudbaseSDK\Model\OTPSendRequest

try {
    $result = $apiInstance->sendOTP($otp_send_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AuthenticationApi->sendOTP: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **otp_send_request** | [**\MudbaseSDK\Model\OTPSendRequest**](../Model/OTPSendRequest.md)|  | |

### Return type

[**\MudbaseSDK\Model\MessageResponse**](../Model/MessageResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `verifyMagicLink()`

```php
verifyMagicLink($verify_magic_link_request): \MudbaseSDK\Model\AuthResponse
```

Verify magic link

Verifies a magic-link token and returns a JWT for the associated user. The request body is `{token}` only. The project context is carried by the stored token data (set when the magic link was sent), not passed in the request.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new MudbaseSDK\Api\AuthenticationApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$verify_magic_link_request = {"token":"eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJlbWFpbCI6InVzZXJAZXhhbXBsZS5jb20iLCJwcm9qZWN0SWQiOiI2ODVhZDMwYmUxMjk5MzJmYmI3YTEwNDciLCJpYXQiOjE3NTA3ODA4OTgsImV4cCI6MTc1MDc4NDQ5OH0.example"}; // \MudbaseSDK\Model\VerifyMagicLinkRequest

try {
    $result = $apiInstance->verifyMagicLink($verify_magic_link_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AuthenticationApi->verifyMagicLink: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **verify_magic_link_request** | [**\MudbaseSDK\Model\VerifyMagicLinkRequest**](../Model/VerifyMagicLinkRequest.md)|  | |

### Return type

[**\MudbaseSDK\Model\AuthResponse**](../Model/AuthResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `verifyOTP()`

```php
verifyOTP($otp_verify_request): \MudbaseSDK\Model\AuthResponse
```

Verify OTP code

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new MudbaseSDK\Api\AuthenticationApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$otp_verify_request = {"identifier":"user@example.com","otp":"123456","projectId":"65f1a2b3c4d5e6f7a8b9c0d1"}; // \MudbaseSDK\Model\OTPVerifyRequest

try {
    $result = $apiInstance->verifyOTP($otp_verify_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AuthenticationApi->verifyOTP: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **otp_verify_request** | [**\MudbaseSDK\Model\OTPVerifyRequest**](../Model/OTPVerifyRequest.md)|  | |

### Return type

[**\MudbaseSDK\Model\AuthResponse**](../Model/AuthResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
