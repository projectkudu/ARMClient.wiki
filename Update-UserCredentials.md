- Get user credential
```
ARMClient.exe get https://management.azure.com/providers/Microsoft.Web/publishingUsers/web?api-version=2014-06-01
```

- Update user credential
```
ARMClient.exe put https://management.azure.com/providers/Microsoft.Web/publishingUsers/web?api-version=2014-06-01 -content:payload.json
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
