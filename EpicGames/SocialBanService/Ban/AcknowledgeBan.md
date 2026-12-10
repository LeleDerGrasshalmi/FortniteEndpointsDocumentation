## Social Ban Service - Acknowledge Ban

Acknowledges an active social ban on the account.

URL: https://social-ban-public-service-prod.ol.epicgames.com/socialban/api/public/v1/:accountId/ban/ack <br/>
Method: POST <br/>
Auth Required: Yes (`social:ban:public:{accountId} UPDATE`)

## Path Parameters

`accountId`: Your Account Id

---

*Example Response (no active ban, `404`)*

```json
{
  "errorCode": "errors.com.epicgames.social.ban.ban_not_found",
  "errorMessage": "Ban for account 94b1569506b04f9f8557af611e8c5e47 does not exist",
  "numericErrorCode": 54002,
  "originatingService": "socialban",
  "intent": "prod"
}
```
