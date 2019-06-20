## Report Providers

A Report Provider can receive an Access Token vie two different flows, an Implicit flow and an Authorization Code flow. With the Implicit flow the Access Token will be provided as a fragment parameter directly to the `redirect_uri`, in the Authorization Code flow, an Authorization Code will be delivered to the `redirect_uri` via a query parameter. The Report Provider will then exchange the Authorization Code for an Access Token by calling and authenticating with the `token_endpoint`.

## Configuration URL

The Configuration URL is an http or https endpoint on standard ports (80, 443) that returns a JSON object with the following parameters:

`redirect_uri`: **REQUIRED** Where the user will be redirected to when he selects a report provider.  
`response_type`: **REQUIRED** Can be set to `'token'` or `'code'` in order to determine which flow to use, Iplicit or Authorization Code.

`client_name`: **OPTIONAL** Human-readable string name of the Report Provider to be presented to the end-user.  
`client_uri`: **OPTIONAL** URL string of a web page providing information about the Report Provider.  
`contacts`: **OPTIONAL** Array of strings representing ways to contact people responsible for this Report Provider, typically email addresses.  
`tos_uri`: **OPTIONAL** URL string that points to a human-readable terms of service document for the Report Provider that describes a contractual relationship between the end-user and the Report Provider that the end-user accepts when using the Report Provider.  
`policy_uri`: **OPTIONAL** URL string that points to a human-readable privacy policy document that describes how the deployment organization collects, uses, retains, and discloses personal data.  
`software_version`: A version identifier string for the Report Provider software.  

***

If the `response_type` is set to `'code'` the following additional parameters are required.

`token_endpoint_auth_method`: **REQUIRED** Must be set to `'private_key_jwt'` since this is the only auth method currently supported.  
`token_endpoint_auth_signing_alg`: **REQUIRED** Must be set to `'RS256'`.  
`jwks_uri`: **REQUIRED** Link to the JWKS formatted public key for this report provider. For the JWKS URI, the `kty` parameter must be `'RSA'` and the `alg` parameter must be `'RS256'` (the second key in the array at https://tools.ietf.org/html/rfc7517#appendix-A.1 is a good example) 

The Configuration URL, the `redirect_uri`, and the `jwks_uri` must all share the same scheme and host.

### Example
The configuration returned by https://reportprovider.kheops.online is:
```json
{
    "redirect_uri":"https://reportprovider.kheops.online/report.html",
    "response_type":"code",
    "jwks_uri":"https://reportprovider.kheops.online/certs",
    "token_endpoint_auth_method":"private_key_jwt",
    "token_endpoint_auth_signing_alg":"RS256",
    "client_name":"Kheops Report Provider",
    "client_uri":"https://kheops.online",
    "contacts":["contact@kheops.online"]
}
```


***

When the user activates the report provider, the user will be redirected to the "redirect_uri" with the following additional query parameters.