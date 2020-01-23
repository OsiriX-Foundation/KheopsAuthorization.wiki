Used to get the list of webhooks for an album.

***URL*** : `/albums/{album_id}/webhooks`

**Method** : `GET`

**Auth Required** : Authorization with a JWT Bearer token with the user as the *sub* claim.

**Headers**

* `Accept` : If present, require that this value be `application/json`

**Query Parameters**

* `limit={limit}` (Optional)
* `offset={offset}` (Optional)


**Success Response**

* **Status** : `200 OK`

Header `X-Total-Count` contains the total number of webhooks for the album
```json
[
    {
        "id": "QAdfIstxuOvwkcm39WEO",
        "url": "https://webhook.site/123456",
        "name": "a name",
        "use_secret": false,
        "new_series": true,
        "new_user": true,
        "enable": true,
        "last_history": [
            "Pass",
            "Pass",
            "Fail",
            "Pass",
            "Fail"
        ],
        "number_of_history": 11
    },
    {
        "id": "kCMP3HU3GvcLOl8rNCLQ",
        "url": "https://webhook.site/abcdef",
        "name": "another name",
        "use_secret": true,
        "new_series": false,
        "new_user": true,
        "enable": true,
        "last_history": [],
        "number_of_history": 0
    },
    {...}
]
```
**Error Response**

If the user is not found<br>
If the album is not found

* **Status** : `404 Not Found`
