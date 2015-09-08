- Login interactively
```
ARMClient.exe login [PROD|DOGFOOD|MOONCAKE]
```
Note: you can also set `ARMCLIENT_ENV` environment variable to `PROD`, `DOGFOOD` or `MOONCAKE` and simply `ARMClient.exe login`

- Login with service principal.  See this [blog](http://blog.davidebbo.com/2014/12/azure-service-principal.html) on how to setup service principal.
```
ARMClient.exe spn [tenant] [appId] (appKey) 
```

- Login with username and password.  This only supports Org Id (non-MSA) account.
```
ARMClient.exe upn [username] (password) 
```

- List token cache (`%USERPROFILE%\.arm`)
```
ARMClient.exe listcache
```

- Clear token cache
```
ARMClient.exe clearcache
```
