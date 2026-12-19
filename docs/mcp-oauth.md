# Google sign-in for the MCP endpoint

Set `MCP_AUTH_MODE=google-oauth` to enable Google sign-in on the HTTP MCP
endpoint. The server requires the Google OAuth web client credentials
(`MCP_OAUTH_GOOGLE_CLIENT_ID` and `MCP_OAUTH_GOOGLE_CLIENT_SECRET`),
`MCP_OAUTH_BASE_URL`, a stable `MCP_OAUTH_SIGNING_KEY` of at least 32
characters, and a comma-separated `MCP_OAUTH_ALLOWED_EMAILS` allowlist.

Register the public MCP origin plus `/auth/callback` with Google. Set
`MCP_OAUTH_CLIENT_REDIRECT_URIS` to the exact redirect URI provided by
the MCP client. Keep the signing key and FastMCP state directory stable
across container restarts.

FastMCP requests offline access and renewed consent from Google at
connection time. It can issue its own refresh token when Google supplies
one. Reconnect existing clients once to acquire a refresh token.
This sign-in grant uses identity scopes and is separate from credentials
used by the tools themselves.
