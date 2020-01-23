Used to create a new webhook to an album. The user must be an admin.

***URL*** : `/albums/{album_id}/webhooks`

**Method** : `POST`

**Auth Required** : Authorization with a JWT Bearer token with the user as the *sub* claim.

**Headers**

* `Accept` : If present, require that this value be `application/json`
* `Content-Type` : Must be : `application/x-www-form-urlencoded`

**Parameters**

* `url={url}`
* `name={description}`
* `secret={secret}` (Optional)
* `new_series={true/false}` by default : false(Optional)
* `new_user={true/false}` by default : false(Optional)
* `enable={true/false}` by default : false (Optional)

**Success Response**

* **Status** : `201 Created`
```json
{
    "id": "QAdfIstxuOvwkcm39WEO",
    "url": "https://webhook.site/123456",
    "name": "the name of the webhook",
    "use_secret": false,
    "new_series": true,
    "new_user": true,
    "enable": true,
    "last_history": [],
    "number_of_history": 0,
    "history": []
}
```
**Error Response**

If the user is not found<br>
If the album is not found

* **Status** : `404 Not Found`

If a parameter is wrong

* **Status** : `400 Bad Request`
