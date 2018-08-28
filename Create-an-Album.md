Used to create an new album. When a user create a new album, he is automatically an admin.

***URL*** : `/album`

**Method** : `POST`

**Auth Required** : Authorization with a JWT Bearer token with the user as the *sub* claim.

**Headers**

* `Accept` : If present, require that this value be `application/json`

**URL Parameters**

* `name={name}` (Optional)
* `description={description}` (Optional)
* `addUser={true/false}` by default : false (Optional)
* `downloadSeries={true/false}` by default : true (Optional)
* `sendSeries={true/false}` by default : true (Optional)
* `deleteSeries={true/false}` by default : false (Optional)
* `addSeries={true/false}` by default : true (Optional)
* `writeComments={true/false}` by default : true (Optional)

**Success Response**

* **Status** : `201 Created`

A JSON 
ADD SAMPLE

**Error Response**

If the user is not found

* **Status** : `404 Not Found`
