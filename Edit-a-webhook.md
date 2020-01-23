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
* `new_series={true/false}` (Optional)
* `new_user={true/false}` (Optional)
* `enable={true/false}` (Optional)

**Success Response**

* **Status** : `200 OK`
```json
{
    "id": "QAdfIstxuOvwkcm39WEO",
    "url": "https://webhook.site/123456",
    "name": "the name of the webhook",
    "use_secret": false,
    "new_series": true,
    "new_user": true,
    "enable": true,
    "last_history": [
        "Pass",
        "Pass",
        "Pass",
        "Fail",
        "Pass"
    ],
    "number_of_history": 13
}
```
**Error Response**

If the user is not found<br>
If the album is not found

* **Status** : `404 Not Found`

If a parameter is wrong

* **Status** : `400 Bad Request`
