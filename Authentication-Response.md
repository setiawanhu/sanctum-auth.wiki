There's 2 types from Laravel Sanctum:

1. SPA Authentication

2. Token Authentication

## SPA Authentication

If the user's login attempt authenticated, the controller will return `user` JSON field which contains user login information by calling `HasAuthInfo::loginInfo()` method.

`HasAuthInfo::loginInfo()` description:

> Get authenticated user's login info after authenticated.

The method may returns `Model` or `array`

## Token Authentication

If the user's login attempt authenticated, the controller will `token` JSON field which contains authentication token by calling `HasApiToken::createToken()` method.