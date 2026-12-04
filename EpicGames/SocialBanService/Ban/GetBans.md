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
