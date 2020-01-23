# Authentication Server API Documentation

Documentation of the Authentication Server REST API to be used as functional specification.

The authentication server APIs are based on the following RFCs.

**Relevant RFCs**

Core OAuth 2.0

* [RFC 6749: The OAuth 2.0 Authorization Framework](https://dx.doi.org/10.17487/rfc6749)
* [RFC 6750: The OAuth 2.0 Authorization Framework: Bearer Token Usage](https://dx.doi.org/10.17487/rfc6750)
* [RFC 6819: OAuth 2.0 Threat Model and Security Considerations](https://dx.doi.org/10.17487/rfc6819)
* [RFC 7235: OAuth 2.0 Hypertext Transfer Protocol (HTTP/1.1): Authentication](https://dx.doi.org/10.17487/rfc7235
)

OAuth 2.0 Grant Requests from Assertions

* [RFC 7521: Assertion Framework for OAuth 2.0 Client Authentication and Authorization Grants](https://dx.doi.org/10.17487/rfc7521)
* [RFC 7522: Security Assertion Markup Language (SAML) 2.0 Profile for OAuth 2.0 Client Authentication and Authorization Grants](https://dx.doi.org/10.17487/rfc7522)
* [RFC 7523: JSON Web Token (JWT) Profile for OAuth 2.0 Client Authentication and Authorization Grants](https://dx.doi.org/10.17487/rfc7523)

Other

* [RFC 7519: JSON Web Token (JWT)](https://dx.doi.org/10.17487/rfc7519)
* [RFC 7520: Examples of Protecting Content Using JSON Object Signing and Encryption (JOSE)](https://dx.doi.org/10.17487/rfc7520)
* [RFC 7515: JSON Web Signature (JWS)](https://dx.doi.org/10.17487/rfc7515)


**Relevant DICOMweb Specifications**

* [DICOMweb](http://dicom.nema.org/medical/dicom/current/output/html/part18.html)
* [WADO-RS Request/Response](http://dicom.nema.org/medical/dicom/current/output/html/part18.html#sect_6.5)
* [STOW-RS Request/Response](http://dicom.nema.org/medical/dicom/current/output/html/part18.html#sect_6.6)
* [QIDO-RS Request/Response](http://dicom.nema.org/medical/dicom/current/output/html/part18.html#sect_6.7)
* [Registry of DICOM Data Elements](http://dicom.nema.org/medical/dicom/current/output/html/part06.html#chapter_6)

## Authentication API

User authentication is out of the scope of the *Authorization Server*. The *Authentication Server* will assume that the client has already been authenticated and is in possession of a SAML assertion or a JWT token provided by an authentication service.

Based on this assertion, or an *Authorization Server* provided *Capability Token*, the user can use this API to obtain *Access Tokens* that can then be used to access secured resources on this server and on the DICOMweb server.

* [[Request an Access Token|Request an Access Token]] : `POST /token`

## Study List

Since the DICOMWeb server doesnot keep a stateful representation of which users have access to which studies/series, it is the responsibility of the *Authorization Server* to provide both query, and study-level metadata resources.

APIs used to request a list of studies are based on QIDO-RS. Only subset of the QIDO specification is implemented.

* [[Get a list of studies|Study List]] : `GET /studies` <br>
*Requires an Access Token with the user as the sub claim.*

    Without specific non-QIDO parameters, this resource will return all studies the user has access to, including the user's *Inbox*, and all studies within *Albums* the user has access to.
    
Study-level metadata WADO-RS queries follow the WADO-RS specification.

* [[Get metadata for a study|Study Metadata]] : `GET /studies/{studyInstanceUID}/metadata` <br>
*Requires an Access Token with the user as the sub claim.*

   Will return metadata for the series the user has access to.

## Studies/Series Favorites

* [[Mark a study as favorite|Study Favorites]] : `PUT /studies/{StudyInstanceUID}/favorites`<br>

* [[Mark a series as favorite|Series Favorites]] : `PUT /studies/{StudyInstanceUID}/series/{SeriesInstanceUID}/favorites`<br>

* [[Remove a study of favorite|Study Remove Favorites]] : `DELETE /studies/{StudyInstanceUID}/favorites`<br>

* [[Remove a series of favorite|Series Remove Favorites]] : `DELETE /studies/{StudyInstanceUID}/series/{SeriesInstanceUID}/favorites`<br>


## Working with the *Inbox*

While these resources are very similar in appearance to STOR-RS resources, they don't accept DICOM objects, and should be considered to be entirely different.

* [[Give a user access to a study (send)|Send Study]] : `PUT /studies/{StudyInstanceUID}/users/{user}`<br>
*Requires an Access Token with a sub claim that specifies a user who has access to at least one series in the study.*

    This resource can be used by a user that has access to at least one series of the specified study to share all accessible series with another user.

* [[Give a user access to a specific series (send)|Send Series]] : `PUT /studies/{StudyInstanceUID}/series/{SeriesInstanceUID}/users/{user}`<br>
*Requires an Access Token with a sub claim of a user that has access to the specified series, or an Access Token with the user as the sub claim.*

    This resource can be used by a user that has access to a series to send the series to another user.

* [[Give a user access to a specific series (self appropriate)|Self Appropriate Series]] : `PUT /studies/{StudyInstanceUID}/series/{SeriesInstanceUID}`<br>
*Requires an Access Token with a sub claim of a user that has access to the specified series, or an Access Token with the user as the sub claim.*

    This resource can be used by a user to claim access to a series UID that is unknown to the authorization server. The user will then be able to get an Access Token that can be used to do an STOW-RS to the DICOMweb server.


* [[Remove a study from the Inbox|Delete study]]  : `DELETE /studies/{StudyInstanceIUD}` <br>
*Requires an Access Token with the user as the sub claim.*

    Relinquishes access to all series in the specified study.

* [[Remove a specific series from the Inbox|Delete Series]] : `DELETE /studies/{StudyInstanceIUD}/series/{SeriesInstanceUID}` <br>
*Requires an Access Token with the user as the sub claim.*

    Relinquishes access to the specified series.

* [[Get comments about a study|Get comments about a study]] : `GET /studies/{StudyInstanceUID}/comments` <br>
*Requires an Access Token with the user as the sub claim.*

* [[Post a comment about a study|Post a comment about a study]] : `POST /studies/{StudyInstanceUID}/comments` <br>
*Requires an Access Token with the user as the sub claim.*

## DICOMweb Capability Tokens

A DICOMweb proxy will provide access to a specific user's content using a service URL that will identify a specific user. For the time being this proxy will be built into the *Authenitication Server*, but in time it may be moved to it's own server. These resources give the user the ability to manage *Capability Tokens*.

* [[Create a capability token|Create a Capability Token]] : `POST /capabilities` <br>
*Requires an Access Token with the *user* specified as the sub claim.*

* [[Get a list of capabilities token|Capabilities Tokens List]] : `GET /capabilities` <br>
*Requires an Access Token with the *user* specified as the sub claim.*

* [[Revoke a capability token|Revoke a Capability Token]] : `POST /capabilities/{capability_id}/revoke` <br>
*Requires an Access Token with the *user* specified as the sub claim.*

* [[Get info about a capability token|Capability Token Info]] : `GET/capabilities/{capability_id}` <br>


## Webhooks

*Not yet implemented*

The *Authentication Server* will need to implement webhooks in order to accomplish tasks such as providing notifications when new series are available for a user. This will be done by implementing an IANSCP that will respond to updates from the DICOM server. The *Authentication Server* will also need to respond to these notifications in order to know to query the DICOM database to update series metadata. Until this is implemented, the *Authorization Server* will poll the DICOMweb server at regular intervals to retrieve study and series metadata.

* [[Create a webhook|Create a webhook]] : `POST /albums/{album_id}/webhooks` <br>
*Requires an Access Token with admin access to the album.*

* [[Get a list of webhooks|Get a list of webhooks]] : `GET /albums/{album_id}/webhooks` <br>

* [[Get a webhook|Get a webhook]] : `Get /albums/{album_id}/webhooks/{webhook_id}` <br>

* [[Trigger a webhook|Trigger a webhook]] : `POST /albums/{album_id}/webhooks/{webhook_id}/trigger` <br>

* [[Edit a webhook|Edit a webhook]] : `PATCH /albums/{album_id}/webhooks/{webhook_id}` <br>

* [[Delete a webhook|Delete a webhook]] : `DELETE /albums/{album_id}/webhooks/{webhook_id}` <br>
*Requires an Access Token with admin access to the album.*

 * [[Webhook request|Webhook request]] : `POST {webhook_url}` <br>

## Working with *Albums*


Albums are groups of series. 

* [[Get a list of albums|Album List]] : `GET /albums` <br>
*Requires an Access Token with the user as the sub claim.*

* [[Get metadata for an album|Get an Album]] : `GET /albums/{album_id}` <br>
*Requires an Access Token with the user as the sub claim. The user must be an user or an admin.*

* [[Create an album|Create an album]] : `POST /albums` <br>
*Requires an Access Token with a *user* specified as the sub claim.*

    The user who creates the album is automatically set as admin.

* [[Edit an album|Edit an album]] : `PATCH/albums/{album_id}` <br>
*Requires an Access Token with a *user* specified as the sub claim.*

* [[Delete an album|Delete an Album]] : `DELETE /albums/{album_id}` <br>
*Requires an Access Token with admin access to the album.*

* [[Add a study|Add a study]] : `PUT/studies/{StudyInstanceIUD}/albums/{album_id}` <br>
*Requires an Access Token with admin access to the album or with write permission.*

* [[Add a series|Add a series]] : `PUT/studies/{StudyInstanceIUD}/series/{SeriesInstanceIUD}/albums/{album_id}` <br>
*Requires an Access Token with admin access to the album or with write permission.*

* [[Remove a study|Remove a study]] : `DELETE /studies/{StudyInstanceIUD}/albums/{album_id}` <br>
*Requires an Access Token with admin access to the album or with write permission.*

* [[Remove a series|Remove a series]] : `DELETE /studies/{StudyInstanceIUD}/series/{SeriesInstanceIUD}/albums/{album_id}` <br>
*Requires an Access Token with admin access to the album or with write permission.*

* Retrieve studies using the study list resource. [here](https://github.com/OsiriX-Foundation/KheopsAuthorization/wiki#study-list)

* [[Add an user|Add an User]] : `PUT /albums/{album_id}/users/{user}` <br>
*Requires an Access Token with admin access to the album or with "addUser" permission.*

* [[Remove an user|Remove an User]] : `DELETE /albums/{album_id}/users/{user}` <br>
*Requires an Access Token with admin access to the album, or an Access Token with the **user** as the sub claim.*

* [[Get the list of users|Get the list of Users]] : `GET /albums/{album_id}/users` <br>
*Requires an Access Token with access to the album.*

* [[Upgrade an user to admin|Upgrade an user to Admin]] : `PUT /albums/{album_id}/users/{user}/admin` <br>
*Requires an Access Token with admin access to the album.*

* [[Downgrade an admin to User|Downgrade an admin to User]] : `DELETE /albums/{album_id}/users/{user}/admin` <br>
*Requires an Access Token with admin access to the album.*

* [[Add an album to favorites|Add an album to favorites]] : `PUT/albums/{album_id}/favorites` <br>
*Requires an Access Token with access to the album.*

* [[Remove an album from favorites|Remove an album from favorites]] : `DELETE /albums/{album_id}/favorites` <br>
*Requires an Access Token with access to the album.*

* [[Post a comment|Post a comment]] : `POST /albums/{album_id}/comments` <br>
*Requires an Access Token with admin access to the album or with "writeComment" permission.*

* [[Get a list of events (comments and/or mutations)|Get a list of events (comments and mutations)]] : `GET /albums/{album_id}/events` <br>
*Requires an Access Token with access to the album.*

## Others

* [[User info|user info]] : `GET /users` <br>
*Requires an Access Token with user access.*

* [[Inbox info|inbox info]] : `GET /inboxinfo` <br>
*Requires an Access Token with user access.*

## Report Providers

* [[Report Providers API|Report Providers API]]  
*Description of the API Report Providers must implement.*

* [[New Report Provider|New Report Provider]] : `POST /albums/{album_id}/reportproviders` <br>
*Requires an Access Token with admin access to the album.*

* [[Generate a report|Generate a report]] : `POST /report` <br>
*Requires an Access Token with access to the album.*

* [[Get a report provider configuration|Get a report provider configuration]] : `GET /reportproviders/{client_id}/configuration` <br>

* [[Get a list of report providers|Get a list of report providers]] : `GET /albums/{album_id}/reportproviders` <br>
*Requires an Access Token with access to the album.*

* [[Get a report provider|Get a report provider]] : `GET /albums/{album_id}/reportproviders/{client_id}` <br>
*Requires an Access Token with access to the album.*

* [[Delete a report provider|Delete a report provider]] : `DELETE /albums/{album_id}/reportproviders/{client_id}` <br>
*Requires an Access Token with admin access to the album.*

* [[Edit a report provider|Edit a report provider]] : `PATCH /albums/{album_id}/reportproviders/{client_id}` <br>
*Requires an Access Token with admin access to the album.*

* [[Test a report provider uri|Test a report provider uri]] : `POST /reportproviders/testuri` <br>


