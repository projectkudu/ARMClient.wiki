- Get user credential
```
ARMClient.exe get /providers/Microsoft.Web/publishingUsers/web?api-version=2014-11-01
```

- Update user credential
```
ARMClient.exe put /providers/Microsoft.Web/publishingUsers/web?api-version=2014-11-01 @payload.json
```
sample payload.json
```json
{
  "properties": {
    "publishingUserName": "myUserName",
    "publishingPassword": "myPassword"
  }
}
```
