Used to get all comments (private and public) and all mutations about an album. For getting events, the user must be a memeber of the album.

***URL*** : `/album/{album}/events`

**Method** : `GET`

**Auth Required** : Authorization with a JWT Bearer token with the user as the *sub* claim.
The user must be a member of the album.

**Headers**

* `Accept` : If present, require that this value be `application/json`

**URL Parameters**


* `types={comments,mutations}` (Optional)
  * "comments" return all publics comments and all pivates comments with the calling user order by date.
  * "mutations" return all events about the album like : AddUser, RemoveUser, PromoteAdmin, DemoteAdmin, CreateAlbum, LeaveAlbum, ImportStudy, ImportSeries, RemoveStudy, RemoveSeries
* `limit={limit}` (Optional)
* `offset={offset}` (Optional)

**Success Response**

* **Status** : `200 OK`

A JSON 
ADD SAMPLE

**Error Response**

If the user is not found.<br>
If the album id does not exist.<br>
If the user is not a member of the album.

* **Status** : `404 Not Found`