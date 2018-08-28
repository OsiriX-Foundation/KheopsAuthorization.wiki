Used to get a specific album 

***URL*** : `/album/{album}`

**Method** : `GET`

**Auth Required** : Authorization with a JWT Bearer token with the user as the *sub* claim.
The user must be an admin or an user of the `{album}`.

**Headers**

* `Accept` : If present, require that this value be `application/json`

**Success Response**

* **Status** : `200 OK`

A JSON 
ADD SAMPLE

**Error Response**

If Queries Parameters are incorrect.

* **Status** : `400 Bad Request`

If the user is not found.<br>
If the album pk does not exist.<br>
If the user is not a memeber of the album.

* **Status** : `404 Not Found`

