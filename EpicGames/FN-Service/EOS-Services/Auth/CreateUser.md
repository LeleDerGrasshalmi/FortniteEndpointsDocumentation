## FN - EOS Services: Create User

Creates an EOS Connect user (`product_user_id`) for an account that has not yet logged in to the deployment, using the `continuation_token` returned by [`/auth/v1/oauth/token`](../README.md) (`404 errors.com.epicgames.eos.auth.user_not_found`).

URL: https://api.epicgames.dev/auth/v1/users <br/>
Method: POST <br/>
Auth Required: Yes (Bearer `continuation_token` from `/auth/v1/oauth/token`)

```json
{
  "deployment_id": "62a9473a2dca46b29ccf17577fcf42d7"
}
```

## Parameters

`deployment_id`: The Deployment Id from env configuration, for `live-fn` it is `62a9473a2dca46b29ccf17577fcf42d7`

---

*Example Response*

```json
{
  "access_token": "REDACTED",
  "token_type": "bearer",
  "expires_at": "2026-12-04T08:34:35.411Z",
  "nonce": "nonce1234567890",
  "features": [
    "AntiCheat",
    "CloverService",
    "CommerceService",
    "Connect",
    "ContentService",
    "Ecom",
    "EpicConnect",
    "FNResonanceService",
    "Inventories",
    "LockerService",
    "MagpieService",
    "MatchHistoryService",
    "Matchmaking Service",
    "NotificationCenter",
    "PCBService",
    "QuestService",
    "Sanctions",
    "Stats"
  ],
  "organization_id": "o-aa83a0a9bc45e98c80c1b1c9d92e9e",
  "product_id": "prod-fn",
  "sandbox_id": "fn",
  "deployment_id": "62a9473a2dca46b29ccf17577fcf42d7",
  "organization_user_id": "000135c3d47e4198a91a01320374fd4d",
  "product_user_id": "0002968544584824a0c528dad8b75bf9",
  "product_user_id_created": true,
  "id_token": "REDACTED",
  "expires_in": 3599
}
```
