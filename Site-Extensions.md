- List Site Extensions for a subscription
```
ARMClient.exe get /subscriptions/{subscription}/resourceGroups/{resourceGroup}/providers/Microsoft.Web/sites/{siteName}/siteextensions?api-version={apiVersion}
```

- Get Site Extension for a subscription
```
ARMClient.exe get /subscriptions/{subscription}/resourceGroups/{resourceGroup}/providers/Microsoft.Web/sites/{siteName}/siteextensions/{siteExtensionName}?api-version={apiVersion}
```

- Delete Site Extension for a subscriptioin
```
ARMClient.exe delete /subscriptions/{subscription}/resourceGroups/{resourceGroup}/providers/Microsoft.Web/sites/{siteName}/siteextensions/{siteExtensionName}?api-version={apiVersion}
```

- Install Site Extension for a subscription
```
ARMClient.exe put /subscriptions/3311c62a-b237-4bbc-b13d-bc82be69e8da/resourceGroups/Default-Web-WestUS/providers/Microsoft.Web/sites/testsite101/siteextensions/filecounter?api-version={apiVersion} @payload.json
```

Example payload.json below
```json
{"properties":{}}
```

```json
{
  "properties":{
    "version": "0.0.1",
    "feed_url": "https://www.myget.org/F/siteextensions-test/"
  }
}
```