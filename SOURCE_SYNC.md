# Source synchronization

Reviewed on 2026-12-10 against getmcpads source revision `c1b22d03`. The previous review used `3e1c2c8`.

## Synchronized in 2.1.3

- The provider-facing part of the token cache, from commits `9e0174f9`, `45e0b296` and the merge `41cd74fe`: renewal five minutes before expiry, and one retry with a new access token when the Data or Admin API answers 401. A refusal from the token endpoint is never retried. This server already kept one access token per process, shared by every tool, so the gateway's cross-request cache keyed by a hash of the client and refresh token is not needed here.

## Reviewed and not synchronized

- Commit `76afe7b3` migrates the gateway to Zod 4, including two-argument `z.record` schemas. This server moved to Zod 4 in 2.1.1 and already uses them.
- No other change touched the gateway's GA4 source between `3e1c2c8` and `c1b22d03`.

## Kept standalone

- **Property allowlist.** The gateway receives the selected properties from its database. This server reads them from the optional `GA4_PROPERTY_IDS`.
- **Refused refresh token.** This server has no stored connection, so it remembers an `invalid_grant` or `admin_policy_enforced` refusal for the life of the process and answers every later call with one re-authorization message naming `GA4_REFRESH_TOKEN`. `invalid_client` and `unauthorized_client` stay ordinary errors.
- **Tool catalog.** The 27 read tools match the gateway's GA4 inventory at `c1b22d03`. No write tool exists here or in the gateway.
- **Privacy.** The redaction of personal identifiers, outbound host limits and redirect refusal are retained.

## Hosted only

Hosted billing, workspaces, account-selection storage, a second OAuth client per connection, creative galleries, alerts, Google Sheets exports, dashboards, client memory, Launcher files and MCP Apps UI are outside this synchronization.

Validation uses synthetic data and a mocked `fetch`. The generated server-card.json is the source of truth for this revision's tool schemas.

Maintainer: the getmcpads team. Contact: hello@getmcpads.com.
