- List Addons
```
ARMClient.exe get /subscriptions/{subscription}/resourceGroups/{resourceGroup}/providers/Microsoft.Web/sites/{siteName}/premieraddons?api-version=2015-04-01
```

- Get Addon
```
ARMClient.exe get /subscriptions/{subscription}/resourceGroups/{resourceGroup}/providers/Microsoft.Web/sites/{siteName}/premieraddons/MyZray?api-version=2015-04-01
```

- Delete an Addon
```
ARMClient.exe delete /subscriptions/{subscription}/resourceGroups/{resourceGroup}/providers/Microsoft.Web/sites/{siteName}/premieraddons/MyZray?api-version=2015-04-01
```

- Install an Addon
```
ARMClient.exe put /subscriptions/{subscription}/resourceGroups/{resourceGroup}/providers/Microsoft.Web/sites/{siteName}/premieraddons/MyZray?api-version=2015-04-01 @payload.json
```

Example payload.json below
```json
{
  "location": "North Central US",
  "plan": {
    "name": "free",
    "publisher": "zend-technologies",
    "product": "z-ray"
  },
  "properties": {}
}
```