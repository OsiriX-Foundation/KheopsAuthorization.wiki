Used to get a specific album 

***URL*** : `/album/{album_id}`

**Method** : `GET`

**Auth Required** : Authorization with a JWT Bearer token with the user as the *sub* claim.
The user must be an admin or an user of the `{album_id}`.

**Headers**

* `Accept` : If present, require that this value be `application/json`

**URL Parameters**

* `includeUsers={true/false}` by default : false

**Success Response**

* **Status** : `200 OK`

```json
{
    "album_id": "37bs6GW5cR",
    "name": "album name",
    "description": "some description",
    "created_time": "2018-09-21T11:50:23",
    "last_event_time": "2018-09-21T11:50:23",
    "number_of_users": 1,
    "number_of_comments": 0,
    "number_of_studies": 0,
    "add_user": false,
    "download_series": true,
    "send_series": true,
    "delete_series": false,
    "add_series": true,
    "write_comments": true,
    "is_favorite": false,
    "notification_new_series": true,
    "notification_new_comment": true,
    "is_admin": true
}
```

**Error Response**

If Queries Parameters are incorrect.

* **Status** : `400 Bad Request`

If the user is not found.<br>
If the album id does not exist.<br>
If the user is not a member of the album.

* **Status** : `404 Not Found`

