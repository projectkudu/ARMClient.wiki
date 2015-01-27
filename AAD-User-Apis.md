- List Users
```
ARMClient.exe get /{tenant}/users?api-version=1.42-previewInternal
```

- Get User
```
ARMClient.exe get /{tenant}/users/{oid}?api-version=1.42-previewInternal
```

- Invite User as Tenant guest  
```
ARMClient.exe post /{tenant}/users?api-version=1.42-previewInternal @payload.json
```
Example payload.json below
```json
{
  "creationType": "Invitation",
  "displayName": "user@live.com",
  "primarySMTPAddress": "user@live.com",
  "userType": "Guest"
}
```
this will return an object that has 
```json
{
  ...
  "inviteTicket": [
    {
      "Ticket": "{GUID}",
      "Type": "Invite"
    }
  ],
  ...
}
```

To redeem the invite above, you sent the following
```
ARMClient POST /{tenant}/redeemInvitation?api-version=1.42-previewInternal @payload.json
```
Example `payload.json` below

```json
{
    "altSecIds": [{
        "identityProvider": null,
        "type": "1", //for MSA accounts
        "key": "{base64 string of user's puid encoded to bytes}"
    }],
     "acceptedAs": "user@live.com",
     "inviteTicket": {
      "Ticket": "{GUID from ticket above}",
      "Type": "Invite"
    }
}
```
