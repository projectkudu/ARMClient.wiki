- List all resources
```
ARMClient.exe get /subscriptions/{sub}/resources?api-version=2014-04-01
```

- Find resources with filter
```
ARMClient.exe get "/subscriptions/{sub}/resources?api-version=2014-04-01&$filter=tagname eq 'hidden-related:/subscriptions/{sub}/resourcegroups/{rg}/providers/Microsoft.Web/serverfarms/{name}'"

ARMClient.exe get "/subscriptions/{sub}/resources?api-version=2014-04-01&$filter=startswith(tagname, 'hidden-related:/subscriptions/{sub}/resourcegroups/{rg}')"
```

Note: See [complete supported filters](https://msdn.microsoft.com/en-us/library/azure/dn790569.aspx) as not all ODATA filter semantic are supported.