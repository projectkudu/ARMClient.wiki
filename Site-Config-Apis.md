- Get Site Config
```
ARMClient.exe get https://management.azure.com/{subscription}/resourceGroups/{resourceGroup}/providers/Microsoft.Web/sites/{site}/config/web?api-version=2014-06-01
```

- Update Site Config  
```
ARMClient.exe put https://management.azure.com/{subscription}/resourceGroups/{resourceGroup}/providers/Microsoft.Web/sites/{site}/config/web?api-version=2014-06-01 -content payload.json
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
