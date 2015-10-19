- Login
```
AADClient.exe login
```

- Get Tenant Details
```
AADClient.exe get-tenant {tenant}
```

- Get Tenant Applications (ServicePrincipals)
```
AADClient.exe get-apps {tenant}
AADClient.exe get-app {tenant} {appId}
```

- Associate Secret with Application (ServicePrincipal)
```
AADClient.exe add-cred {tenant} {appId} {secret}
```

- Get Application (ServicePrincipal) JWT by Password Credential 
```
AADClient.exe spn {tenant} {appId} {secret}
```

- Associate Certificate with Application (ServicePrincipal)
```
AADClient.exe add-cred {tenant} {appId} {cerFile}
```

- Get Application (ServicePrincipal) JWT by Certificate
```
AADClient.exe spn {tenant} {appId} {pfxFile} {pfxPassword}
```

- Delete Credential from Application (ServicePrincipal)
```
AADClient.exe del-cred {tenant} {appId} {keyId}
```
