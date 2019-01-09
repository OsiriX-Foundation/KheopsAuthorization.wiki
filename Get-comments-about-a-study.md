Used to get comments (private and public) about a study. For getting comments, the user must have minimum one series.

***URL*** : `/studies/{StudyInstanceUID}/comments`

**Method** : `GET`

**Auth Required** : Authorization with a JWT Bearer token with the user as the *sub* claim.
The user must be am admin or an user with "comments" permission.

**Headers**

* `Accept` : If present, require that this value be `application/json`
* `Content-Type` : Must be : `application/x-www-form-urlencoded`

**Parameters**


* `limit={limit}` (Optional)
* `offset={offset}` (Optional)

**Success Response**

* **Status** : `200 OK`

Comments are sorted by descending date.

```json
[
    {
        "event_type": "Comment",
        "origin_name": "user1@domain.com",
        "comment": "second comment",
        "post_date": "2018-09-23T06:59:01",
        "is_private": true,
        "target_name": "user2@domain.com"
    },
    {
        "event_type": "Comment",
        "origin_name": "user1@domain.com",
        "comment": "first comment",
        "post_date": "2018-09-21T06:59:02",
        "is_private": false
    },
    {...}
]
```
The response is a JSON array of comments.<br>
Comments can be : private or public.<br>
Public comment : 
```json
{
    "event_type": "Comment",
    "origin_name": "user1@domain.com",
    "comment": "first comment",
    "post_date": "2018-09-21T06:59:02",
    "is_private": false
}
```
Private comment :
```json
{
    "event_type": "Comment",
    "origin_name": "user1@domain.com",
    "comment": "second comment",
    "post_date": "2018-09-23T06:59:01",
    "is_private": true,
    "target_name": "user2@domain.com"
}
```

**Error Response**

If the user is not found.<br>
If the study is not found.

* **Status** : `404 Not Found`

If parameters are bad (limit=-4).

* **Status** : `400 Bad Request`