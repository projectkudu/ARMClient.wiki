- List Web Hosting Plans for a subscription  (Web Hosting Plan is the same as Server Farms).
```
CSMClient.exe get https://management.azure.com/subscriptions/{subscription}/providers/Microsoft.Web/serverFarms?api-version=2014-06-01
```

- List Web Hosting Plans for a resource group
```
CSMClient.exe get https://management.azure.com/subscriptions/{subscription}/resourceGroups/{resourceGroup}/providers/Microsoft.Web/serverFarms?api-version=2014-06-01
```

- Get Web Hosting Plan
```
CSMClient.exe get https://management.azure.com/subscriptions/{subscription}/resourceGroups/{resourceGroup}/providers/Microsoft.Web/serverFarms/{planName}?api-version=2014-06-01
```

- Update Web Hosting Plan
```
CSMClient.exe put https://management.azure.com/subscriptions/{subscription}/resourceGroups/{resourceGroup}/providers/Microsoft.Web/serverFarms/{planName}?api-version=2014-06-01 -content:payload.json
```

Example payload to set adminSiteName.
```
{
  "location": "{location}",
  "properties": {
    "adminSiteName": "{siteName}"
  }
}
```

- Delete Web Hosting Plan
```
CSMClient.exe delete https://management.azure.com/subscriptions/{subscription}/providers/Microsoft.Web/serverFarms/{serverFarm}?api-version=2014-04-01
```