## Entitlement Service - Account Entitlements

URL: https://entitlement-public-service-prod08.ol.epicgames.com/entitlement/api/account/:accountId/entitlements <br/>
Method: GET <br/>
Auth Required: Yes (`entitlement:account:{accountId}:entitlements READ`)

## Path Parameters

`accountId`: Your Account Id

## Query Parameters

`namespace`: Optional, filter entitlements by namespace (e.g. `fn`) <br/>
`entitlementName`: Optional, filter by exact entitlement name (e.g. `Fortnite_Free`) <br/>
`start`: Optional, pagination offset (defaults to `0`) <br/>
`count`: Optional, maximum number of entitlements to return

---

*Example Response (shortened)*

```json
[
  {
    "id": "REDACTED",
    "entitlementName": "Fortnite_Free",
    "namespace": "fn",
    "catalogItemId": "48ff3f41680e403bb2717737f68731c5",
    "store": "EGS",
    "accountId": "REDACTED",
    "identityId": "REDACTED",
    "entitlementType": "ENTITLEMENT",
    "grantDate": "2026-07-15T16:42:40.244Z",
    "consumable": false,
    "status": "ACTIVE",
    "active": true,
    "useCount": 0,
    "originalUseCount": 0,
    "platformType": "EPIC",
    "created": "2026-07-15T16:42:40.246Z",
    "updated": "2026-07-15T16:42:40.246Z",
    "groupEntitlement": false,
    "country": "TR",
    "readFromCache": false
  },
  {
    "id": "REDACTED",
    "entitlementName": "045a89e535a1419ba1f790b7e1954af8",
    "namespace": "fn",
    "catalogItemId": "045a89e535a1419ba1f790b7e1954af8",
    "store": "EGS",
    "accountId": "REDACTED",
    "identityId": "REDACTED",
    "entitlementType": "AUDIENCE",
    "grantDate": "2026-07-18T09:35:48.903Z",
    "consumable": false,
    "status": "ACTIVE",
    "active": true,
    "useCount": 0,
    "originalUseCount": 0,
    "platformType": "EPIC",
    "created": "2026-07-18T09:35:48.907Z",
    "updated": "2026-07-18T09:35:48.907Z",
    "groupEntitlement": false,
    "country": "TR",
    "readFromCache": false
  }
]
```
