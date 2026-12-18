# Avatar Service

Fortnite outfit avatars of accounts, used by the Epic Games social overlay (friends list, party, group chats). Every route takes the avatars deployment id `9c9906b240c74a92a6b9100d6e4ccbd0`. Requests need an account access token (`eg1`); an EOS token is rejected with 401.

## Status

As of December 2026 the service is switched off for accounts: the assignment and settings routes return 403 `Account is not entitled to access this deployment` on every account and OAuth client tested (`launcherAppClient2` and the launcher's browser sign-in client, accounts that own Fortnite). Only the fallback avatar route still answers. The launcher's feature flags (EGL 0.137) ship `social-avatars` as `{"enabled": false}`, with `social-avatars-backend` still pointing at `api.epicgames.dev` and the deployment id above.

## Hosts

- api.epicgames.dev (path prefix `/epic/avatar`)
- avatars-service-prod.social.live.on.epicgames.com (older)

Avatar image URLs contain `{}`, replace it with the height in pixels.
