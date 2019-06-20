## Report Providers

A Report Provider can receive an Access Token vie two different flows, an Implicit flow and an Authorization Code flow. With the Implicit flow the Access Token will be provided as a fragment parameter directly to the `redirect_uri`, in the Authorization Code flow, an Authorization Code will be delivered to the `redirect_uri` via a query parameter. The Report Provider will then exchange the Authorization Code for an Access Token by calling and authenticating with the `token_endpoint`.

## Configuration URL

The Configuration URL is an http or https endpoint on standard ports (80, 443) that returns a JSON object with the following parameters:

`redirect_uri`: **REQUIRED** Where the user will be redirected to when he selects a report provider.  
`response_type`: **REQUIRED** can be set to `'token'` or `'code'` in order to determine which flow to use, Iplicit or Authorization Code.

If the `response_type` is set to `'code'` the following additional parameters are required.

`token_endpoint_auth_method`: **REQUIRED** Must be set to `'private_key_jwt'` since this is the only auth method currently supported.  
`token_endpoint_auth_signing_alg`: **REQUIRED** Must be set to `'RS256'`.  
`jwks_uri`: **REQUIRED** Link to the JWKS formatted public key for this report provider. For the JWKS URI, the `kty` parameter must be `'RSA'` and the `alg` parameter must be `'RS256'` (the second key in the array at https://tools.ietf.org/html/rfc7517#appendix-A.1 is a good example) 

The Configuration URL, the `redirect_uri`, and the `jwks_uri` must all share the same scheme and host.


***

When the user activates the report provider, the user will be redirected to the "redirect_uri" with the following additional query parameters.