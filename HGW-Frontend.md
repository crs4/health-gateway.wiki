# REST API Methods

## POST /oauth2/token/

Obtain an OAuth2 access token to be used to make requests to the other API functions

### Headers

**Content-type**: application/x-www-form-urlencoded

**Accept**: application/json

**Body Params**:
* **client_id**: the oauth2 client id assigned during the enrollment phase
* **client_secret**: the oauth2 client secret assign during the enrollment phase
* **grant_type**: type of grant used. It must be `client_credentials`

**Success Response Params**:
* **access_token**: the authorization token to use to make REST request 
* **token_type**: the token type. Is always `Bearer`
* **expires_in**: number of seconds after which the token expires
* **scope**: the scope assigned to the token

**Error Response Params**:
* **error**: an error description. Possible values are: `invalid_client`, `unsupported_grant_type`

**Response Status Codes**
* **200 OK**: the token has been created correctly
* **400 Bad Request**: one of the parameters were missing or it was wrong
* **401 Unauthorized**: the client parameters where wrong

**Request Example**
```http
POST /oauth2/token/ HTTP/1.1
Host: localhost
Content-Type: application/x-www-form-urlencoded
Accept: application/json

client_id=client_id&client_secret=client_secret&grant_type=client_credentials
```

**Success Response Example**
```http
HTTP/1.1 200 OK
Content-Type: application/json

{
    "token_type": "Bearer",
    "expires_in": 36000,
    "access_token": "9hxb6IiuEYfj3Z02r7jrTYNsoSZUqB",
    "scope": "flow_request:read flow_request:write messages:read sources:read"
}
```

**Failure Response Example**
```http
HTTP/1.1 401 Unauthorized
Content-Type: application/json

{
    "error": "invalid_client"
}
```