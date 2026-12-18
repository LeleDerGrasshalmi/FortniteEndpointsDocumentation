## Avatar Service - Avatar Settings

Currently returns 403, see the [Status](../README.md#status) note.

URL: https://api.epicgames.dev/epic/avatar/v1/:deploymentId/accounts/:accountId/settings <br/>
Method: GET <br/>
Auth Required: Yes (Account Auth)

## Path Parameters

`deploymentId`: `9c9906b240c74a92a6b9100d6e4ccbd0` <br/>
`accountId`: Your Account Id (another account's id returns 403)

---

*Example Response*

```json
{
  "avatar": {
    "avatarId": "AthenaCharacter:cid_defaultoutfit[2,6]",
    "url": "https://cosmo.fdeb.live.use1a.on.epicgames.com/cdn-cgi/image/height={},format=png/v1/item/HNbvcohOxY4TnWtpDLdeUInh7V_DipmSPvrhzLo6A6I/png"
  },
  "sync": true
}
```

*Example Response (403, current state)*

```json
{
  "errorCode": "403",
  "errorMessage": "Account is not entitled to access this deployment",
  "intent": "prod",
  "messageVars": [],
  "numericErrorCode": -1,
  "originatingService": "avatar-service-v2-api"
}
```
