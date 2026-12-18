## FN EOS Magpie Service: Inventory

URL: https://gc.svc.live.fngw.ol.epicgames.com/api/magpie/v2/deployment/:deploymentId/domain/:domain/account/:accountId/workspace/:workspace/linkMode/:linkMode/inventory <br/>
Method: GET <br/>
Auth Required: Yes ([EOS Connect Token](../README.md), `MagpieService` Client Feature)

## Path Parameters

`deploymentId`: The Deployment Id from env configuration, for `live-fn` it is `62a9473a2dca46b29ccf17577fcf42d7` <br/>
`domain`: The domain name, for Fortnite it is `FN1` <br/>
`accountId`: Your Account Id <br/>
`workspace`: The workspace name, usually `default` <br/>
`linkMode`: The link mode, usually `live`

## Query Parameters

`moduleFilters`: Required, filter(s) in the format `{moduleId}:{itemFilter}` (URL-encoded). Use `*` for all items in a module, `|` to filter multiple item paths within a module (e.g. `{moduleId}:/MorningBell/Delilah/Item00|/MorningBell/Delilah/Item01`), or `,` to query multiple modules at once <br/>
`includeMetadata`: Optional (`true`/`false`, defaults to `false`), includes `entitlementMetadata` and module-level `metadata` in the response

---

*Example Response (Sprites, shortened)*

```json
{
  "accountId": "REDACTED",
  "deploymentId": "62a9473a2dca46b29ccf17577fcf42d7",
  "domain": "FN1",
  "inventory": [
    {
      "counts": {
        "Currency_ExtractionPoints": 198950,
        "PeelyBones_Variant_A": 2,
        "TreasureChest_Variant_A": 2
      },
      "entitlementMetadata": {
        "PeelyBones_Variant_A": "{\"xp\":2075,\"ml\":false,\"bdg\":1}",
        "TreasureChest_Variant_A": "{\"xp\":3600,\"ml\":false,\"bdg\":3}"
      },
      "metadata": "{\"EquippedVariant\":\"None\",\"StarterRelic\":\"None\",\"PityScore\":0}",
      "metadataSchemaVersion": 0,
      "moduleId": "05b7e211-c684-4622-a9e2-10e6ede94d60",
      "purchasedEntitlementConsequentialToGameplay": false
    }
  ],
  "linkMode": "live",
  "workspace": "default"
}
```

*Example Response (Gizmos)*

```json
{
  "accountId": "REDACTED",
  "deploymentId": "62a9473a2dca46b29ccf17577fcf42d7",
  "domain": "FN1",
  "inventory": [
    {
      "counts": {
        "/MorningBell/Delilah/Item00": 107,
        "/MorningBell/Delilah/Item01": 660
      },
      "entitlementMetadata": {},
      "metadataSchemaVersion": 0,
      "moduleId": "8b991104-a282-4fa3-a5ba-3242cec8e739",
      "purchasedEntitlementConsequentialToGameplay": false
    }
  ],
  "linkMode": "live",
  "workspace": "default"
}
```
