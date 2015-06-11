- List all providers
```
ARMClient.exe get "/subscriptions/%sub%/providers?api-version=2015-01-01"

Include metadata

ARMClient.exe get "/subscriptions/%sub%/providers?api-version=2015-01-01&$expand=metadata"
```

- Get Microsoft.Web provider
```
ARMClient.exe get "/subscriptions/%sub%/providers/Microsoft.Web?api-version=2015-01-01"
```

- Register Microsoft.Web provider
```
ARMClient.exe post "/subscriptions/%sub%/providers/Microsoft.Web/register?api-version=2015-01-01"
```
