Used to get a list of albums for a given user.

***URL*** : `/album`

**Method** : `GET`

**Auth Required** : Authorization with a JWT Bearer token with the user as the *sub* claim.

**Headers**

* `Accept` : If present, require that this value be `application/json`

**URL Parameters**

* `name={name}` 
   * \*{name} : end with
   * {name}\* : start with
   * \*{name}\* : contain
* `isFavorite={true/false}` by default : false
* `created_time={date}` 
* `last_event_time={date}` 
   * -{date} : before the date (include date)
   * {date}- : after the date (include date)
   * {date_1}-{date_2} : from date_1 to date_2 (include date)
   * date format : YYYYMMDD

* `limit={limit}`
* `offset={offset}`
* `fuzzymatching={true/false}` by default : false

**Success Response**

* **Status** : `200 OK`

Header `X-Total-Count` contains the total number of albums to which the user has access 

A JSON 
ADD SAMPLE

**Error Response**

If Queries Parameters are incorrect.

* **Status** : `400 Bad Request`

If the user was not found

* **Status** : `404 Not Found`

