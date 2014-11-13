- List Sites for a subscription
```
CSMClient.exe get https://management.azure.com/subscriptions/{subscription}/providers/Microsoft.Web/sites?api-version=2014-06-01
```

- List Sites for a resource group
```
CSMClient.exe get https://management.azure.com/subscriptions/{subscription}/resourceGroups/{resourceGroup}/providers/Microsoft.Web/sites?api-version=2014-06-01
```

- Get Site 
```
CSMClient.exe get https://management.azure.com/subscriptions/{subscription}/resourceGroups/{resourceGroup}/providers/Microsoft.Web/sites/{site}?api-version=2014-06-01
```

- Create Site 
```
CSMClient.exe put https://management.azure.com/subscriptions/{subscription}/resourceGroups/{resourceGroup}/providers/Microsoft.Web/sites/{site}?api-version=2014-06-01 -content:payload.json
```
Example payload.json below
```
{
  "location": "{location}",
  "properties": {
    "name": "{site}"
  }
}
```

- Update Site 
```
CSMClient.exe put https://management.azure.com/subscriptions/{subscription}/resourceGroups/{resourceGroup}/providers/Microsoft.Web/sites/{site}?api-version=2014-06-01 -content:payload.json
```

- Delete Site 
```
CSMClient.exe delete https://management.azure.com/subscriptions/{subscription}/resourceGroups/{resourceGroup}/providers/Microsoft.Web/sites/{site}?api-version=2014-06-01
```