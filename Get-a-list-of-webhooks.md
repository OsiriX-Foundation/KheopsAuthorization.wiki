Used to get the list of webhooks for an album.

***URL*** : `/albums/{album_id}/webhooks`

**Method** : `GET`

**Auth Required** : Authorization with a JWT Bearer token with the user as the *sub* claim.

**Headers**

* `Accept` : If present, require that this value be `application/json`

**Query Parameters**

* `limit={limit}` (Optional)
* `offset={offset}` (Optional)
* `url={url}` (Optional) Can be used to find out if a webhook with the same url already exists. 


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
        "events": ["new_series","new_user"],
        "enabled": true,
        "last_triggers": [
            "pass",
            "pass",
            "fail",
            "pass",
            "fail"
        ],
        "number_of_triggers": 11
    },
    {
        "id": "kCMP3HU3GvcLOl8rNCLQ",
        "url": "https://webhook.site/abcdef",
        "name": "another name",
        "use_secret": true,
        "events": ["new_series"],
        "enabled": true,
        "last_triggers": [],
        "number_of_triggers": 0
    },
    {...}
]
```
`webhooks` are sorted by creation date from most recent to oldest.<br>
`last_triggers` are sorted from most recent to oldest.

**Error Response**

If the user is not found<br>
If the album is not found

* **Status** : `404 Not Found`
