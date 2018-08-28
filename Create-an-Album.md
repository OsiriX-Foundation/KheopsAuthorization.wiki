Used to create an new album. When a user create a new album, he is automatically an admin.

***URL*** : `/album`

**Method** : `POST`

**Auth Required** : Authorization with a JWT Bearer token with the user as the *sub* claim.

**Headers**

* `Accept` : If present, require that this value be `application/json`

**URL Parameters**

* `name={name}`
* `description={description}`
* `addUser={true/false}` by default : false
* `downloadSeries={true/false}` by default : true
* `sendSeries={true/false}` by default : true
* `deleteSeries={true/false}` by default : false
* `addSeries={true/false}` by default : true
* `writeComments={true/false}` by default : true

**Success Response**

* **Status** : `201 Created`

A JSON 
ADD SAMPLE

**Error Response**

If the user is not found

* **Status** : `404 Not Found`
