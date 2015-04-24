- List all hosting environments
```
ARMClient.exe get /subscriptions/{sub}/resourceGroups/{rg}/providers/Microsoft.Web/hostingEnvironments?api-version=2015-02-01
```

- Create/Update hosting environment
```
ARMClient.exe put /subscriptions/{sub}/resourceGroups/{rg}/providers/Microsoft.Web/hostingEnvironments/{name}?api-version=2015-02-01 <payload>
```
sample payload
```json
{
  "location": "West US",
  "properties": {
    "vnetName": "bogusName",
    "vnetResourceGroupName": "bogusResourceGroup"
  }
}
```

- Delete hosting environment 
```
ARMClient.exe delete /subscriptions/{sub}/resourceGroups/{rg}/providers/Microsoft.Web/hostingEnvironments/{name}?api-version=2015-02-01
```


