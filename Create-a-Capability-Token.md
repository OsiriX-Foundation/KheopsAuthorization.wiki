This resource can be used by a user that want to create a capability token.


**URL** : `/capabilities`

**Method** : `POST`

**Auth Required** : Authorization with a JWT Bearer token with the user as the sub claim.

**URL Parameters**

* `title={title}` title of the token
* `scope_type=user` or `album`
    *  if scope_type=album `album={album_id}`
* `expiration_time={time}`
* `not_before_time={time}`
* `read_permission={boolean}` (Optionnal) default value : false
    * Only if read_permission=true
    * `appropriate_permission={boolean}` (Optionnal) default value : false
    * `download_permission={boolean}`(Optionnal) default value : false
* `write_permission={boolean}` (Optionnal) default value : false


**Success Response**

If the study was shared successfully.

* **Status** : `201 Created`
```json
{
    "id": 2,
    "secret": "yCq8BB4f5OESEknoLUbL0Z",
    "title": "Twitter token",
    "issued_at_time": "2018-10-22T14:20:59.790Z",
    "not_before_time": "2018-10-22T14:20:59.734Z",
    "expiration_time": "2019-01-22T14:20:59.734Z",
    "revoked": false,
    "read_permission": true,
    "write_permission": false,
    "download_permission": true,
    "appropriate_permission": false,
...
    "scope_type": "album",
    "scope_album": 2
or
    "scope_type": "user"
}
```
**Error Response**

If validation of the token fails:

* **Status** : `400 Bad Request`

If no authentication token is supplied: (Don't forget to return the WWW-authenticate header)

* **Status** : `401 Unauthorized`

If the user specified in the sub claim does not have access to any series of the specified study.

* **Status** : `403 Forbidden`
