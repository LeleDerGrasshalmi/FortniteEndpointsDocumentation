## FN Service - Extractable Relics Catalog

URL: https://fngw-mcp-gc-livefn.ol.epicgames.com/fortnite/api/game/v2/extractablerelics/:moduleId/:version/getBackendCatalog/ <br/>
Method: GET <br/>
Auth Required: Yes (User access token / No special Perm)

## Path Parameters

`moduleId`: The Extractable Relics module ID (e.g. `828c9446-3eb8-497e-a282-d95b92243c14` for Ch7S4 or `05b7e211-c684-4622-a9e2-10e6ede94d60` for Ch7MS) <br/>
`version`: Catalog version integer (incremented when new sprites/variants are added, e.g. `14`, `15`)

---

*Example Response (shortened)*

```json
{
  "PeelyBones_Variant_A": {
    "_private": false,
    "_protected": false,
    "attributes": {
      "bIsStarter": false,
      "summonCost": 1250
    },
    "templateId": "ExtractableRelic:peelybones_variant_a"
  },
  "TreasureChest_Variant_A": {
    "_private": false,
    "_protected": false,
    "attributes": {
      "bIsStarter": false,
      "summonCost": 1500
    },
    "templateId": "ExtractableRelic:treasurechest_variant_a"
  }
}
```
