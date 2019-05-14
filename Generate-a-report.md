Used by the report provider for getting the configuration

***URL*** : `/reportproviders/{client_id}/configuration`

**Method** : `GET`

**Headers**

* `Accept` : If present, require that this value be `application/json`

**Success Response**

* **Status** : `200 OK`

```json
{
    "album_id": "bSoeD2cxuv",
    "client_id": "BdwHkGxafhtG3mZ03T1HV7",
    "issuer": "http://129.194.108.221:7575",
    "return_uri": "http://129.194.108.221:7575/albums/bSoeD2cxuv",
    "dicomweb_endpoint": "http://129.194.108.221:7575/api",
    "wado_endpoint": "http://129.194.108.221:7575/api",
    "token_endpoint": "http://129.194.108.221:7575/api/token",
    "introspect_uri": "http://129.194.108.221:7575/api/token/introspect",
    "userinfo_endpoint": "http://129.194.108.221:7575/api/userinfo",
    "jwks_uri": "http://129.194.108.221:7575/api/certs"
}
```

**Error Response**

If the client id is not found <br>

* **Status** : `400 Bad Request`

