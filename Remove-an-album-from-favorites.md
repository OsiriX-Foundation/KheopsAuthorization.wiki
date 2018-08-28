Used to remove an album to favorites. For removing an album, the calling user must be a member of the album.

***URL*** : `/album/{album}/favorites`

**Method** : `DELETE`

**Auth Required** : Authorization with a JWT Bearer token with the user as the *sub* claim.
The user must be a member of the album.

**Success Response**

* **Status** : `200 OK`

A JSON 
ADD SAMPLE

**Error Response**

If the user is not found.<br>
If the album pk does not exist.<br>
If the user is not a memeber of the album.

* **Status** : `404 Not Found`