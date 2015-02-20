- Deploy ARM template (more complete API documentation can be found [here](http://msdn.microsoft.com/en-us/library/azure/dn790549.aspx). Also, you can find more samples [here](https://github.com/davidebbo/AzureWebsitesSamples/tree/master/ARMTemplates))
```
ARMClient.exe put /subscriptions/{subscription}/resourceGroups/{resourceGroup}/deployments/{name}?api-version=2014-04-01 @template.json
```

Sample template.json to create empty site below.
```json
{
  "properties": {
    "templateLink": {
      "uri": "https://dl.dropboxusercontent.com/u/2209341/EmptySite.json",
      "contentVersion": "1.0.0.0",
    },
    "mode": "Incremental",
    "parameters": {
      "siteName": { "value": "{site}" },
      "hostingPlanName": { "value": "{webhostingplan}" },
      "siteLocation": { "value": "{location}" },
    } 
  }
}
```
