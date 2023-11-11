# Summary
* Uses [Auth0](https://auth0.com)
* Added in the following PRs:
  * https://github.com/mzogheib/hippo/pull/1

# Session & token expiry

## API - Node.js
- Set the `accessToken` expiry under _Applications > APIs > Name of API_
- When client side apps (below) request access to this API (by logging in with a specified `audience`) their `accessToken`s will expire by this time
- In order for client side apps to use a `refreshToken` for this API enable "Allow Offline Access" under _Applications > APIs > Name of API_

## Regular web app - Next.js
- `@auth0/nextjs-auth0`
- Ensure `offline_access` is added to `scope`
- `getAccessToken()` will use the `refreshToken` to get a new `accessToken` if the current one has expired
  - https://github.com/auth0/nextjs-auth0/blob/main/src/session/get-access-token.ts#L295

## Single page app - React
- `@auth0/auth0-react`
- `getAccessTokenSilently()` will fetch a new token itself if the current `accessToken` will expire within 60 seconds
  - https://github.com/auth0/auth0-spa-js/blob/main/src/Auth0Client.ts#L639
  - If `useRefreshTokens` is set on `Auth0Provider` then a `refreshToken` will be used to get the new `accessToken`. The expiry times for the `refreshToken` can be configured in the application settings.
  - Otherwise, a hidden iframe would be used. So long as the user is logged in a new token will be retrieved.