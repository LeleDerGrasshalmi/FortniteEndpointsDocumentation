## Social Ban Service - Get Account Bans

URL: https://social-ban-public-service-prod.ol.epicgames.com/socialban/api/public/v1/:accountId <br/>
Method: GET <br/>
Auth Required: Yes (`social:ban:public:{accountId} READ`)

## Path Parameters

`accountId`: Your Account Id

---

*Example Response (no bans)*

```json
{
  "bans": [],
  "warnings": []
}
```

*Example Response (with active ban)*

```json
{
  "bans": [
    {
      "acked": false,
      "starts_at": "2026-08-06T10:02:24.934Z",
      "duration_s": 2592000,
      "name": {
        "features": [
          "TEXT_CHAT",
          "VOICE_CHAT",
          "FRIENDS_INVITES",
          "MEDIA_UPLOAD",
          "LFG"
        ]
      }
    }
  ],
  "warnings": []
}
```
