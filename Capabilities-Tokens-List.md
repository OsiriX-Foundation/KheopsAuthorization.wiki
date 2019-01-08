Used to get a list of capabilities token for a given user.

**URL** : `/capabilities`

**Method** : `GET`

**Auth Required** : Authorization with a JWT Bearer token with the user as the sub claim.

**URL Parameters**

* `show_revoked={boolean}` (Optionnal) default value : false

**Success Response**

* **Status** : `200 OK`

The results are sort by `issued_at_time` descending

```json
[
    {
        "id": "KbSVRVsa0r",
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
        "scope_type": "user"
    },
    {...}
]
```
**Error Response**

If the user is not found

* **Status** : `404 Not Found`
