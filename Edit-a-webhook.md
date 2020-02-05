Used to edit a webhook to an album. The user must be an admin.

***URL*** : `/albums/{album_id}/webhooks/{webhook_id}`

**Method** : `PATCH`

**Auth Required** : Authorization with a JWT Bearer token with the user as the *sub* claim.

**Headers**

* `Accept` : If present, require that this value be `application/json`
* `Content-Type` : Must be : `application/x-www-form-urlencoded`

**Parameters**

* `url={url}` (Optional)
* `name={name}` (Optional)
* `secret={secret}` (Optional)
* `event={event}` 
  * event : new_series, new_user.<br>
    `event` can be send multiple times.
* `enabled={true/false}` (Optional)

**Success Response**

* **Status** : `200 OK`
```json
{
    "id": "QAdfIstxuOvwkcm39WEO",
    "url": "https://webhook.site/123456",
    "name": "the name of the webhook",
    "use_secret": false,
    "events": ["new_series","new_user"],
    "enabled": true,
    "last_triggers": [
        "pass",
        "pass",
        "pass",
        "fail",
        "pass"
    ],
    "number_of_triggers": 13
}
```
`last_triggers` are sorted from most recent to oldest.
**Error Response**

If the user is not found<br>
If the album is not found

* **Status** : `404 Not Found`

If a parameter is wrong

* **Status** : `400 Bad Request`
