Used to post a comment (private or public) about an album. For posting a comment, the user must be an admin or an user with "comments" permission.

***URL*** : `/album/{album}/comments`

**Method** : `POST`

**Auth Required** : Authorization with a JWT Bearer token with the user as the *sub* claim.
The user must be am admin or an user with "comments" permission.

**Headers**

* `Accept` : If present, require that this value be `application/json`

**URL Parameters**

* `comment={comment}`
* `private={true/false}` by default : false (Optional)
  * `user={user}` used only if private = true

**Success Response**

* **Status** : `200 OK`

A JSON 
ADD SAMPLE

**Error Response**

If the calling user is not an admin or if he have not "comment" permission.

* **Status** : `403 Forbidden`

If the user is not found.<br>
If the album pk does not exist.<br>
If the user is not a memeber of the album.

* **Status** : `404 Not Found`