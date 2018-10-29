This resource can be used just with a capability token (no more authorization needed)


**URL** : `/capabilities/{capability_token}`

**Method** : `GET`

**Auth Required** : -

**Headers**

* `Accept` : If present, require that this value be `application/json`

**Success Response**

If the token was created successfully.

* **Status** : `200 Ok`
```json
{
    "not_before_time": "2018-10-22T14:20:59.734Z",
    "expiration_time": "2019-01-22T14:20:59.734Z",
    "revoked": false,
    "read_permission": true,
    "write_permission": false,
    "download_permission": true,
    "appropriate_permission": false,
```
```json
    "scope_type": "album",
    "scope_album": 2
```
or
```json
    "scope_type": "user"
}
```
**Error Response**

If the token are unknow

* **Status** : `404 Not Found`
