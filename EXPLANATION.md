## Bug

The bug was in `HttpClient.request()`. If `oauth2Token` was a plain object that had `accessToken` and `expiresAt`, it would pass the second test. The issue arose when the `accessToken` inside that object was invalid, `request()` did not refresh the token.

## Cause

The original code only refreshed the token if it was **missing** or **expired and an instance of `OAuth2Token`**:

```ts
if (
  !this.oauth2Token ||
  (this.oauth2Token instanceof OAuth2Token && this.oauth2Token.expired)
) {
  this.refreshOAuth2();
}
```

- Plain object tokens with `accessToken` and `expiresAt` were ignored, creating a gap.

## Fix

I solved this by **adding this edge case to the `if` condition** to refresh or create a new token:

```ts
if (
  !this.oauth2Token ||
  this.oauth2Token.expired ||
  !(this.oauth2Token instanceof OAuth2Token)
) {
  this.refreshOAuth2();
}
```

- This ensures **missing, expired, or invalid tokens** are automatically refreshed.
- Minimal change, all tests pass, including the “plain object token” test.

## Edge Case Not Covered

- A token object could exist with missing or malformed fields (e.g., no `accessToken`).
