## Content Service - Launch: Link (v4)

Launches or queues a link/playlist on the connected Fortnite client for the authenticated user.

URL: https://content-service.bfda.live.use1a.on.epicgames.com/api/content/v4/launch/link/:linkCode <br/>
Method: POST <br/>
Auth Required: Yes (user `eg1` access token)

## Headers

`Content-Type`: application/json

<br/>

```json
{}
```

## Path Parameters

`linkCode`: The link mnemonic or playlist ID, e.g. `2669-9538-6802` or `playlist_defaultsolo`

---

*Example Response (client online)*

```json
{
  "status": "notified"
}
```

*Example Response (client offline, queued)*

```json
{
  "status": "queued"
}
```

*Example Response (invalid link code, `400`)*

```json
{
  "errorCode": "errors.com.epicgames.content-service.invalid_link_code",
  "errorMessage": "Invalid link code: nonexistent_test_code_123",
  "host": "content-service.bfda.live.use1a.on.epicgames.com",
  "method": "POST",
  "path": "/api/content/v4/launch/link/nonexistent_test_code_123"
}
```
