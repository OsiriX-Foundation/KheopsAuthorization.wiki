Used by the report provider for getting the configuration

***URL*** : `/reportproviders/{client_id}/configuration`

**Method** : `GET`

**Headers**

* `Accept` : If present, require that this value be `application/json`

**Success Response**

* **Status** : `200 OK`

```json
{
    "album_id": "MccuyuRanT",
    "client_id": "q9ZTMv3fW7ta0Npg1caGMF",
    "issuer": "https://kheops",
    "return_uri": "https://kheops/albums/MccuyuRanT",
    "dicomweb_uri": "https://kheops/api",
    "wado_uri": "https://kheops/api",
    "token_uri": "https://kheops/api/token",
    "introspect_uri": "https://kheops/api/token/introspect"
}
```

**Error Response**

If the client id is not found <br>

* **Status** : `400 Bad Request`

