- Get Application Diagnostics Settings
```
ARMClient.exe get "/subscriptions/{subscription}/resourceGroups/{resourceGroup}/providers/Microsoft.Web/sites/{site}/config/logs?api-version=2015-02-01"
```

- Update Application Diagnostics Settings
```
ARMClient.exe put "/subscriptions/{subscription}/resourceGroups/{resourceGroup}/providers/Microsoft.Web/sites/{site}/config/logs?api-version=2015-02-01" "{properties:{applicationLogs:{fileSystem:{level:'Off'}}}}"
```