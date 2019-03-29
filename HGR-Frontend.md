# HGW Frontend

## POST /oauth2/token/

Obtain an OAuth2 access token to be used to make requests to the other API functions

### Headers

**Content-type**: application/json

**Accept**: application/json

**Body Params**:
 * **client_id**: the oauth2 client id assigned during the enrollment phase
 * **client_secret**: the oauth2 client secret assign during the enrollment phase
 * **grant_type**: type of grant used. It must be `client_credentials`

**Response Params**:
 * **access_toke**: the authorization token to use to make REST request 
 * **token_type**: the token type. Is always `Bearer`
 * **expires_in**: number of seconds after which the token expires
 * **scope**: the scope assigned to the token

**Request Example**