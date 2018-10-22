This resource can be used by a user that want to create a capability token.


**URL** : `/capabilities`

**Method** : `POST`

**Auth Required** : Authorization with a JWT Bearer token with the user as the sub claim.

**URL Parameters**

* `title={title}` title of the token
* `scope_type=user` or `album`
    *  if scope_type=album `album={album_id}`
* `expiration_time={time}`
* `not_before_time={time}`
* `read_permission={boolean}`


@NotNull @FormParam("read_permission") boolean readPermission,
@NotNull @FormParam("appropriate_permission") boolean appropriatePermission,
@NotNull @FormParam("download_permission") boolean downloadPermission,
@NotNull @FormParam("write_permission") boolean writePermission,
If album and inbox are null, the send request send all studies from inbox and all albums.

Use **only one** of these two parameters for specify the source of the study


**Success Response**

If the study was shared successfully.

* **Status** : `204 No Content`

**Error Response**

If validation of the token fails:

* **Status** : `400 Bad Request`

If no authentication token is supplied: (Don't forget to return the WWW-authenticate header)

* **Status** : `401 Unauthorized`

If the user specified in the sub claim does not have access to any series of the specified study.

* **Status** : `403 Forbidden`
