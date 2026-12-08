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

`moduleFilters`: Required, filter(s) in the format `{moduleId}:{itemFilter}` (URL-encoded). Use `*` for all items in a module, `|` to filter multiple item paths within a module (e.g. `{moduleId}:/MorningBell/TurtlePecan/Item00|/MorningBell/TurtlePecan/Item01`), or `,` to query multiple modules at once <br/>
`includeMetadata`: Optional (`true`/`false`, defaults to `false`), includes `entitlementMetadata` and module-level `metadata` in the response

## Known Module IDs

| Feature | Season | `moduleId` | Filter / Notes |
| --- | --- | --- | --- |
| Sprites | Legacy / C7 | `05b7e211-c684-4622-a9e2-10e6ede94d60` | `*` |
| Sprites | C7S3 | `70329e8f-f377-4a73-90cf-76b7ace87a07` | `*` |
| Sprites | C8S1 | `9cdd0076-97b9-428c-913a-acb19654245e` | `*` (`Currency_ExtractionPoints` = Sprite Dust, etc.) |
| Gizmos (Delilah) | Legacy | `8b991104-a282-4fa3-a5ba-3242cec8e739` | `/MorningBell/Delilah/Item00...` |
| Gizmos (TurtlePecan) | C8S1 | `d5e519aa-b495-4104-93a1-e7b82f0a95dc` | `/MorningBell/TurtlePecan/Item00`, `Item01`, `Item03`, `Item05` (and `.../UnseenStatus`) |

---

*Example Response (Sprites - C8S1, shortened)*

```json
{
  "accountId": "REDACTED",
  "deploymentId": "62a9473a2dca46b29ccf17577fcf42d7",
  "domain": "FN1",
  "inventory": [
    {
      "counts": {
        "Currency_ExtractionPoints": 14700,
        "Knight_Variant_Base": 2,
        "Nox_Variant_Base": 2,
        "Burdee_Variant_Base": 2
      },
      "entitlementMetadata": {
        "Knight_Variant_Base": "{\"xp\":75,\"ml\":false,\"bdg\":1}",
        "Nox_Variant_Base": "{\"xp\":0,\"ml\":false,\"bdg\":0}",
        "Burdee_Variant_Base": "{\"xp\":75,\"ml\":false,\"bdg\":1}"
      },
      "metadata": "{\"EquippedVariant\":\"None\",\"StarterRelic\":\"Nox_Variant_Base\",\"PityScore\":0}",
      "metadataSchemaVersion": 0,
      "moduleId": "9cdd0076-97b9-428c-913a-acb19654245e",
      "purchasedEntitlementConsequentialToGameplay": false
    }
  ],
  "linkMode": "live",
  "workspace": "default"
}
```

*Example Response (Gizmos - TurtlePecan)*

```json
{
  "accountId": "REDACTED",
  "deploymentId": "62a9473a2dca46b29ccf17577fcf42d7",
  "domain": "FN1",
  "inventory": [
    {
      "counts": {
        "/MorningBell/TurtlePecan/Item05": 2
      },
      "moduleId": "d5e519aa-b495-4104-93a1-e7b82f0a95dc",
      "purchasedEntitlementConsequentialToGameplay": false
    }
  ],
  "linkMode": "live",
  "workspace": "default"
}
```
