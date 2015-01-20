- Get Site Config
```
ARMClient.exe get /{subscription}/resourceGroups/{resourceGroup}/providers/Microsoft.Web/sites/{site}/config/web?api-version=2014-11-01
```

- Update Site Config  
```
ARMClient.exe put /{subscription}/resourceGroups/{resourceGroup}/providers/Microsoft.Web/sites/{site}/config/web?api-version=2014-11-01 @payload.json
```
Example payload.json below
```json
{
  "properties": {
    "httpLoggingEnabled": false,
    "detailedErrorLoggingEnabled": true
  }
}
```
