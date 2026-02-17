# Explanation of Bug Fix

## What was the bug?

The `HttpClient` did not handle tokens that were plain objects.  
The `request()` method only refreshed the token if it was `null` or an expired `OAuth2Token`.  
Plain objects like `{ accessToken: "stale", expiresAt: 0 }` were ignored, so requests failed to include the Authorization header.

## Why did it happen?

The code relied on an `instanceof OAuth2Token` check.  
When a plain object was assigned, it was neither `null` nor an instance of `OAuth2Token`, so the refresh logic was skipped.  
Additionally, headers were only set for `OAuth2Token` instances.

## Why does your fix solve it?

The condition was updated to:

```ts
if (!(this.oauth2Token instanceof OAuth2Token) || this.oauth2Token.expired) {
  this.refreshOAuth2();
}
```

- Any non-OAuth2Token value triggers a refresh

- Expired tokens still trigger a refresh

- Minimal, reviewable change that passes all tests

## Edge case not covered

- Malformed OAuth2Token instances (e.g., missing or empty accessToken)

- Current tests do not verify behavior if the internal token fields are corrupted, but it would fail safely by producing an empty Authorization header.
