Used to get a webhook for an album.

***URL*** : `/albums/{album_id}/webhooks/{webhook_id}`

**Method** : `GET`

**Auth Required** : Authorization with a JWT Bearer token with the user as the *sub* claim.

**Headers**

* `Accept` : If present, require that this value be `application/json`

**Query Parameters**

* `limit={limit}` (Optional)
* `offset={offset}` (Optional)

`Limit` and `offset` are used for the webhook history

**Success Response**

* **Status** : `200 OK`

```json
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
    "number_of_history": 11,
    "history": [
        {
            "id": "tHjsRP7tCHl2L8TilXe08pmEJYikj0",
            "attempt": 5,
            "status": 404,
            "is_manual_trigger": false,
            "type": "NEW_USER"
        },
        {
            "id": "GOj8EwCfKRtNb8NxkMbCwYBH5aZY58",
            "attempt": 1,
            "status": 200,
            "is_manual_trigger": false,
            "type": "NEW_SERIES"
        },
        {...}
    ]
}
```
**Error Response**

If the user is not found<br>
If the webhook is not found<br>
If the album is not found

* **Status** : `404 Not Found`
