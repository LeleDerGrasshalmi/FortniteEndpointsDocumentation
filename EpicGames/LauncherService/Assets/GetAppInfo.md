## Launcher Service - Assets: App Info

URL: https://launcher-public-service-prod06.ol.epicgames.com/launcher/api/public/assets/platform/:platform/label/:label/appInfo <br/>
Method: POST <br/>
Auth Required: Yes

```json
{
  "appKeys": [
    {
      "artifactId": "Fortnite",
      "catalogId": "4fe75bbc5a674f4f9b356b5c90567da5",
      "sandboxId": "fn"
    }
  ]
}
```

## Path Parameters

`platform`: See [Platforms](../README.md#data) <br/>
`label`: The label, usually `Live`

## Parameters

`appKeys`: Can contain multiple entries <br/>
`appKeys[].artifactId`: The App Name (from Catalog Item) <br/>
`appKeys[].catalogId`: The Catalog-Item Id <br/>
`appKeys[].sandboxId`: The Catalog Namespace

---

*Example Response*

Apps the account does not own or that have no build for `platform` are left out (e.g. `Linux` returns `[]` for Fortnite). `metadata` and `sdMetaHash` are only present when the build has them.

```json
[
  {
    "appName": "Fortnite",
    "assetId": "Fortnite",
    "buildVersion": "++Fortnite+Release-44.10-CL-61568780-Windows",
    "catalogItemId": "4fe75bbc5a674f4f9b356b5c90567da5",
    "labelName": "Live-Windows",
    "metadata": {
      "hasDependencyConfig": true,
      "installationPoolId": "FortniteInstallationPool"
    },
    "namespace": "fn",
    "sdMetaHash": "c7f01216bd3d37ef6b4eae08bf34ecf670b908ca37770031b60c5424afcc7ab8"
  }
]
```

*Example Response (400, body without `appKeys`)*

```json
{
  "errorCode": "errors.com.epicgames.launcher.bad_argument",
  "errorMessage": "Please check the request. Required request.appKeys are missed.",
  "messageVars": [],
  "numericErrorCode": 30016,
  "originatingService": "launcher-service",
  "intent": "prod"
}
```

*Example Response (400, body is an array)*

```json
{
  "errorCode": "errors.com.epicgames.common.json_parse_error",
  "errorMessage": "Sorry, we were unable to parse the JSON you sent. Please ensure that you sent valid JSON.",
  "messageVars": [],
  "numericErrorCode": 1020,
  "originatingService": "launcher-service",
  "intent": "prod"
}
```
