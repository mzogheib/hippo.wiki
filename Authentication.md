# Summary
* Uses [Auth0](https://auth0.com)
* Added in the following PRs:
  * https://github.com/mzogheib/hippo/pull/1

# Session & token expiry
## RWA
- `@auth0/nextjs-auth0`
- Need to refresh the token manually
## SPA
- `@auth0/auth0-react`
- `getAccessTokenSilently()` will fetch a new token itself if the current `accessToken` will expire within 60 seconds
