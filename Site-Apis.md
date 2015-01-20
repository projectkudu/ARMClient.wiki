- List Sites for a subscription
```
ARMClient.exe get /subscriptions/{subscription}/providers/Microsoft.Web/sites?api-version=2014-11-01
```

- List Sites for a resource group
```
ARMClient.exe get /subscriptions/{subscription}/resourceGroups/{resourceGroup}/providers/Microsoft.Web/sites?api-version=2014-11-01
```

- Get Site 
```
ARMClient.exe get /subscriptions/{subscription}/resourceGroups/{resourceGroup}/providers/Microsoft.Web/sites/{site}?api-version=2014-11-01
```

- Create or Update Site 
```
ARMClient.exe put /subscriptions/{subscription}/resourceGroups/{resourceGroup}/providers/Microsoft.Web/sites/{site}?api-version=2014-11-01 @payload.json
```
Example payload.json below
```json
{
  "location": "{location}",
  "properties": {
    "serverFarm": "{serverFarm}"
  }
}
```

- Delete Site 
```
ARMClient.exe delete /subscriptions/{subscription}/resourceGroups/{resourceGroup}/providers/Microsoft.Web/sites/{site}?api-version=2014-11-01
```