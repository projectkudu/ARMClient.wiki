- List Users
```
ARMClient.exe get /{tenant}/users?api-version=1.5
```

- Get User
```
ARMClient.exe get /{tenant}/users/{oid}?api-version=1.5
```

- Invite User as Tenant guest  
```
ARMClient.exe post /{tenant}/users?api-version=1.5 @payload.json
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
