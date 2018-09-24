Used to add an admin or upgrade an user to admin to an album. For adding an admin, the calling user must be an admin.

***URL*** : `/album/{album}/users{user}/admin`

**Method** : `PUT`

**Auth Required** : Authorization with a JWT Bearer token with the user as the *sub* claim.
The user must be an admin of the `{album}`.

**Headers**

* `Accept` : If present, require that this value be `application/json`

**Success Response**

* **Status** : `200 OK`

```json
{
    "user_name": "user@domain.com",
    "is_admin": true
}
```

**Error Response**

If the calling user is not an admin.

* **Status** : `403 Forbidden`

If the user is not found.<br>
If the album pk does not exist.<br>
If the user is not a member of the album.

* **Status** : `404 Not Found`