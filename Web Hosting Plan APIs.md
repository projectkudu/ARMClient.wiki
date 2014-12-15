- List Web Hosting Plans for a subscription  (Web Hosting Plan is synonym Server Farm).
```
ARMClient.exe get https://management.azure.com/subscriptions/{subscription}/providers/Microsoft.Web/serverFarms?api-version=2014-06-01
```

- List Web Hosting Plans for a resource group
```
ARMClient.exe get https://management.azure.com/subscriptions/{subscription}/resourceGroups/{resourceGroup}/providers/Microsoft.Web/serverFarms?api-version=2014-06-01
```

- Get Web Hosting Plan
```
ARMClient.exe get https://management.azure.com/subscriptions/{subscription}/resourceGroups/{resourceGroup}/providers/Microsoft.Web/serverFarms/{planName}?api-version=2014-06-01
```

- Update Web Hosting Plan
```
ARMClient.exe put https://management.azure.com/subscriptions/{subscription}/resourceGroups/{resourceGroup}/providers/Microsoft.Web/serverFarms/{planName}?api-version=2014-06-01 -content:payload.json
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
ARMClient.exe delete https://management.azure.com/subscriptions/{subscription}/providers/Microsoft.Web/serverFarms/{serverFarm}?api-version=2014-04-01
```