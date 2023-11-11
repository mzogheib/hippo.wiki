# Summary
* Uses [Auth0](https://auth0.com)
* Added in the following PRs:
  * https://github.com/mzogheib/hippo/pull/1

# Session & token expiry
## API - Node.js
- Set the `accessToken` expiry under _Applications > APIs > Name of API_
- When client side apps (below) request access to this API (by logging in with a specified `audience`) their `accessToken`s will expire by this time
## Regular web app - Next.js
- `@auth0/nextjs-auth0`
- Need to refresh the token manually
## Single page app - React
- `@auth0/auth0-react`
- `getAccessTokenSilently()` will fetch a new token itself if the current `accessToken` will expire within 60 seconds
  - https://github.com/auth0/auth0-spa-js/blob/main/src/Auth0Client.ts#L1165
