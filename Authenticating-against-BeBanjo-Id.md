> **Note:** We have new docs! Please make your changes there [bebanjo/docs](https://github.com/bebanjo/docs)

OAuth2 is a protocol that lets external applications authenticate user credentials against **Id** (BeBanjo's centralized authentication server)

All integrators need to ask [BeBanjo Support](mailto:support@bebanjo.com) to register the applications they want to integrate to get started.

Before doing it, they need to know the HTTPS endpoint where the application is going to be deployed, and a redirect URI which is able to handle the responses from the OAuth server. 

A registered OAuth application is assigned a unique Client ID and Client Secret. The Client Secret should not be shared. Both tokens are relevant for the authentication process.

## Authorization Code Grant Flow (AKA Web Flow)

This is a description of the OAuth2 flow for 3rd party websites.

The typical usage scenario occurs when a user tries to access your application without being authorized.

### 1. Redirect users to Id for authorization

The first step is to redirect the user to this URL (**Note that all URLs for id are accessed through HTTPS**)

    GET https://id.bebanjo.net/oauth/authorize

### Parameters

Name | Type | Description
-----|------|--------------
`response_type` | `string`| **Required**  the value of this field is always the same: `code`, and represents the grant flow used.
`client_id`|`string` | **Required**. The client ID you received from BeBanjo when your application was registered.
`redirect_uri`|`string` | The URL in your app where users will be sent after being authorized. See details below about [redirect urls](#redirect-urls).
`state`|`string` | **Required** An unguessable random string. It is used to protect against cross-site request forgery attacks.

For example:

`GET https://id.bebanjo.net/oauth/authorize?response_type=code&client_id=4c10...2e&redirect_url=https://yourapp.com/auth/callback&state=2ad..fd`

### 2. Log in

Id will show a login form, where the user should enter their credentials:

![untitled](https://cloud.githubusercontent.com/assets/210307/5963043/fcab4aaa-a7e8-11e4-93a8-e645d78d5648.png)

### 3. **Id** redirects back to your site

If the user has successfully logged in, Id will consider the user as authorized, and redirect the browser back to the `redirect_uri`, with a temporary code in a `code` parameter as well as the state you provided in
the previous step in a `state` parameter.

Something like:

`302 https://yourapp.com/auth/callback?code=9ab...34c&state=2ad..fd`

**If the states don't match, the request has been created by a third party and the process should be aborted.**

This code is necessary to get an `access_token`, which will be used in the future to access user information in Id.

### 4. Request an access token to consume the API of Id

Id provides an API endpoint to retrieve information about the user authenticated. 

To consume this information you need an access token, which can be obtained by issuing the following request:

    POST https://id.bebanjo.net/oauth/token

### Parameters

Name | Type | Description
-----|------|---------------
`grant_type`|`string` | **Required**. A string representing the grant code flow used, it will be always `authorization_code`.
`client_id`|`string` | **Required**. The client ID you received from Id when your application was registered.
`client_secret`|`string` | **Required**. The client secret you received from Id when your application was registered.
`code`|`string` | **Required**. The code you received as a response when you were redirected after a succesful log-in in step 3.
`redirect_uri`|`string` | The URL in your app where users will be sent after authorization. See details below about [redirect urls](#redirect-urls).

### Response

By default, the response will include the following form:

```   
{ 
"access_token": "8fe666a6f387f2bb4486ef25af85060d789ef7415437b43f25594a543ad6b045",
"token_type": "bearer",
"expires_in": 6990,
"refresh_token": "e2d3b432032f71e5d593c03dadabe6af35308bd561a4b12b8591cfb0bb029f60"
}
```

encoded as a query string.

### 5. Use the access token to access the API

You can now use the access to make requests to the Id API on a behalf of a user.

    GET /api/v1/users/me.json
    
You need to pass the token in the Authorization header

    Authorization: Bearer OAUTH_TOKEN
    
Using the example above:

    Authorization: Bearer 8fe666a6f387f2bb4486ef25af85060d789ef7415437b43f25594a543ad6b045

For example, using curl you can set the Authorization header like this:

    curl -H "Authorization: Bearer OAUTH-TOKEN"  https://id.bebanjo.net/api/v1/users/me.json


## Redirect URLs

The `redirect_uri` parameter is optional. If left out, Id will
redirect users to the callback URL configured by support when they registered your application. If provided, the redirect URL's host and port must exactly
match the callback URL. The redirect URL's path must reference a
subdirectory of the callback URL.

    CALLBACK: http://example.com/path

    GOOD: http://example.com/path
    GOOD: http://example.com/path/subdir/other
    BAD:  http://example.com/bar
    BAD:  http://example.com/
    BAD:  http://example.com:8080/path
    BAD:  http://oauth.example.com:8080/path
    BAD:  http://example.org

## Common errors for the authorization request


If the client\_id and or client\_secret you pass are incorrect you will be redirected to this page, after login in step 2.

![screenshot_42](https://cloud.githubusercontent.com/assets/210307/5960967/80fcbfec-a7d9-11e4-8c9c-71c3da1047f9.png)


This same error will be shown if in [step 1](https://github.com/bebanjo/support/wiki/Oauth-integration-with-Id#1-redirect-users-to-id-for-authorization) you provide a `response_type` other than `code`.

To solve these error, go back and make sure you have the correct credentials for your OAuth application. Double check the `client_id` and `client_secret` with BeBanjo to make sure they are correct and being passed correctly. 

Also, make sure you are including the `code` response type when requesting the auth token in [step 1](https://github.com/bebanjo/support/wiki/Oauth-integration-with-Id#1-redirect-users-to-id-for-authorization).

## Additional Resources

* [OAuth2 simplified](https://aaronparecki.com/articles/2012/07/29/1/oauth2-simplified)
* [Authorization Code Grant Flow (AKA Web Application Flow) in the Oauth 2 spec](https://tools.ietf.org/html/rfc6749#section-4.1)
* [Omniauth, a library for building oauth clients for ruby applications](https://github.com/intridea/omniauth#omniauth-standardized-multi-provider-authentication)
