
Used to exchange a SAML assertion, JWT token, or a Capability Token for a JWT Access Token that can be used to access the secured resources on the Authentication Server and WADO-RS and STOR-RS on the associated DICOMWeb server.

Currently only Google JWT Access Tokens, self-signed JWTs, and Capability Tokens are implemented. 

A scope must be specifed when requesting an Access Token that will be used to access a specific series. 

**Scope**

Optional: Specify a scope to receive a token that can be used to access a specific series. For example : `StudyInstanceUID=1.3.46.670589.11.1.5.0.7116.2012100313043060185 SeriesInstanceUID=2.16.840.1.113669.632.20.1211.10000098591`

**Access Token**

The returned Access Token will be a JWT Bearer Token. 
The JOSE Header of the JWT will be:

```json
{
    "typ": "JWT",
    "alg": "HS256"
}
```

The claims will include:

- iss
- sub
- aud
- exp
- iat
- jti

Private claims

- study_uid (UID) `Optional: Gives access to the study on the DICOMweb server`
- series_uid (UID) `Optional: Gives access to the series on the DICOMweb server`
- capability (boolean) `Gives access to the capability resources`
- 

Example:

```json
{
    "sub": "spalte@naturalimage.ch",
    "aud": "https://dicom.kheops.ch", 
    "exp": 1300819380,
    "study_uid": "1.3.46.670589.11.1.5.0.7116.2012100313043060185",
    "series_uid": "2.16.840.1.113669.632.20.1211.10000098591"
}
```

And finally the HMAC signature. 

**Superuser JWT Tokens**

Tokens signed using the Superuser HMAC secret will have the following claims:

- sub
- email
- issuer

For example:

```json
{
  "sub": "104391482349171837576",
  "email": "spalte@naturalimage.ch",
  "iss": "authorization.kheops.online",
}
```

***

**URL** : `/token`

**Method** : `POST`

**Parameters**

Note that the `Content-Type` must be `application/x-www-form-urlencoded`

Pass the seriesInstanceUID and StudyInstanceUID scopes if this token will be used to access image data via WADO on the DICOMweb Server.

For SAML Assertions

* `grant_type` : "urn:ietf:params:oauth:grant-type:saml2-bearer" *required*
* `assertion` : SAML assertion *required*
* `scope` : UIDs of the study and series *optional*<br>

For JWT tokens

* `grant_type` : "urn:ietf:params:oauth:grant-type:jwt-bearer" *required*
* `assertion` : JWT token *required*
* `scope` : UIDs of the study and series *optional*<br>

For *Capability Tokens*
* `grant_type` : "urn:x-kheops:params:oauth:grant-type:capability" *required*
* `assertion` : Capability Token *required*
* `scope` : UIDs of the study and series *optional*<br>


For *Unknown Bearer Tokens*
When the caller doesn't know if the token is a capability token or a JWT
* `grant_type` : "urn:x-kheops:params:oauth:grant-type:unknown-bearer" *required*
* `assertion` : The Bearer Token *required*
* `scope` : UIDs of the study and series *optional*<br>

**Success Response**

Upon successful validation of the assertion and, if a scope is specified, confirmation that the user has access to the requested study, this resource will return an access_token.

* **Status** : `200 OK`
* **Content** : 
```json
{
    "access_token": "eyJhbGciOiJIUzI1NiIsImtpZCI6IjEifQ.eyJzdWIiOiIxMDQzOTE0ODIzNDkxNzE4Mzc1NzYifQ.zkqemWjCKVUqoRpPtoxUrocAw8uo63Q49-bXlG7G6m8",
    "token_type": "Bearer",
    "expires_in": 3600
}
```

**Error Response**

If validation of the assertion fails :

* **Status** : `400 Bad Request`
* **Content** :
````json
{
    "error": "invalid_grant",
    "error_description": "Audience validation failed"
}
````

If the user does not have access to the scope :

* **Status** : `400 Bad Request`
* **Content** :
````json
{
    "error": "invalid_scope",
    "error_description": "Unauthorized scope"
}
````