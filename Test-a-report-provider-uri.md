Used to test the report provider configuration uri.

***URL*** : `/reportproviders/testuri`

**Method** : `POST`

**Auth Required** : Authorization with a JWT Bearer token with the user as the *sub* claim.

**Headers**

* `Content-Type` : Must be : `application/x-www-form-urlencoded`

**Parameters**

* `url={url}`

**Success Response**

* **Status** : `200 OK`

**Error Response**

If the url is not valid <br>

* **Status** : `400 Bad Request`
