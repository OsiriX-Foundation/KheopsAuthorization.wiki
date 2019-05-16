Used for calling the report provider from the application

***URL*** : `/report/`

**Method** : `POST`

**Headers**

* `Content-Type` : Must be : `application/x-www-form-urlencoded`

**Query Parameters**

* `access_token={access_token}`
* `clientId={client_id}`
* `StudyInstanceUID={study_instance_UID}` (can be an array)

**Success Response**

* **Status** : `302 FOUND`

**Error Response**

