Used to add a study. For adding a study, the user must be an admin or an user with "addSeries" permission.

***URL*** : `/studies/{StudyInstanceIUD}/albums/{to_album_id}`

**Method** : `PUT`

**Auth Required** : Authorization with a JWT Bearer token with the user as the *sub* claim.
The user must an admin or an user with "addSeries" permission.

**URL Parameters**

* `album={from_album_id}` (Optional)
* `inbox={boolean}` (Optional)

If album and inbox are null, the send request send all studies from inbox and all albums.<br>
Use **only one** of these two parameters for specify the source of the study.


**Success Response**

* **Status** : `201 Created`

**Error Response**

If the user is not an admin or an user with "addSeries" permission.

* **Status** : `403 Forbidden`

If the user is not found.<br>
If the album id does not exist.<br>
If the user is not a member of the album.<br>
If the study is not present in the source.

* **Status** : `404 Not Found`