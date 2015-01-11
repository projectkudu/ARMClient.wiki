- List Sites for a subscription
```
ARMClient.exe get https://management.azure.com/subscriptions/{subscription}/providers/Microsoft.Web/sites?api-version=2014-06-01
```

- List Sites for a resource group
```
ARMClient.exe get https://management.azure.com/subscriptions/{subscription}/resourceGroups/{resourceGroup}/providers/Microsoft.Web/sites?api-version=2014-06-01
```

- Get Site 
```
ARMClient.exe get https://management.azure.com/subscriptions/{subscription}/resourceGroups/{resourceGroup}/providers/Microsoft.Web/sites/{site}?api-version=2014-06-01
```

- Create or Update Site 
```
ARMClient.exe put https://management.azure.com/subscriptions/{subscription}/resourceGroups/{resourceGroup}/providers/Microsoft.Web/sites/{site}?api-version=2014-06-01 -content payload.json
```
Example payload.json below
```
{
  "location": "{location}",
  "properties": {
    "serverFarm": "{serverFarm}"
  }
}
```

- Delete Site 
```
ARMClient.exe delete https://management.azure.com/subscriptions/{subscription}/resourceGroups/{resourceGroup}/providers/Microsoft.Web/sites/{site}?api-version=2014-06-01
```