Used to know if an user name or user email is valid.

***URL*** : `/users`

**Method** : `GET`

**Auth Required** : Authorization with a JWT Bearer token with the user as the *sub* claim.


**Headers**

* `Accept` : If present, require that this value be `application/json`

**Query Parameters**

* `reference={reference}` 
   * `{reference}` can be **email** or **sub**
* `album={albumId}` (optional)
* `studyInstanceUID={studyInstanceUID}` (optional)

**Success Response**

* **Status** : `200 OK`

```json
{
    "email": "user@domain.com",
    "sub": "3685d976-f1d6-443c-95d4-95ee4b749878"
}
```
or
```json
{
    "email": "user@domain.com",
    "sub": "3685d976-f1d6-443c-95d4-95ee4b749878",
    "album_access": true
}
```
or
```json
{
    "email": "user@domain.com",
    "sub": "3685d976-f1d6-443c-95d4-95ee4b749878",
    "study_access": true
}
```

**Error Response**

If the calling user is a capability token with album scope

* **Status** : `403 Forbidden`

If the user reference is unknow.<br>

* **Status** : `204 No Content`