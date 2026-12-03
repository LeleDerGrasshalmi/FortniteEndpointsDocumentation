## EOS Auth Service - OAuth: Token

URL: https://api.epicgames.dev/epic/oauth/v2/token <br/>
Method: POST <br/>
Auth Required: Yes (Basic Authentication where the username is the Client Id and the password is the Client Secret)

## Headers

`Content-Type`: application/x-www-form-urlencoded

## Parameters

`grant_type`: The OAuth 2.0 grant type (e.g. `exchange_code`, `client_credentials`) <br/>
`exchange_code`: (for `exchange_code`) The exchange code obtained from `/account/api/oauth/exchange` <br/>
`token_type`: (optional) e.g. `epic_id` <br/>
`deployment_id`: An EOS deployment ID (e.g. `62a9473a2dca46b29ccf17577fcf42d7` for `live-fn`)

---

*Example Response (`exchange_code` Grant)*

```json
{
  "scope": "basic_profile friends_list offline_access presence",
  "token_type": "bearer",
  "access_token": "REDACTED",
  "refresh_token": "REDACTED",
  "expires_in": 7200,
  "expires_at": "2026-12-03T22:49:49.989Z",
  "refresh_expires_in": 15552000,
  "refresh_expires_at": "2027-06-01T20:49:49.990Z",
  "account_id": "94b1569506b04f9f8557af611e8c5e47",
  "client_id": "ec684b8c687f479fadea3cb2ad83f5c6",
  "application_id": "fghi4567FNFBKFz3E4TROb0bmPS8h1GW",
  "merged_accounts": [],
  "acr": "AAL1",
  "auth_time": "2026-12-03T20:49:49.983Z"
}
```

*Example Response (`client_credentials` Grant)*

```json
{
  "token_type": "bearer",
  "access_token": "REDACTED",
  "expires_in": 14400,
  "expires_at": "2026-12-04T00:50:16.434Z",
  "client_id": "ec684b8c687f479fadea3cb2ad83f5c6",
  "application_id": "fghi4567FNFBKFz3E4TROb0bmPS8h1GW"
}
```
