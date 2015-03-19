- List Users
```
ARMClient.exe get /{tenant}/users?api-version=1.42-previewInternal
```

- Get User
```
ARMClient.exe get /{tenant}/users/{oid}?api-version=1.42-previewInternal
```

- List Groups user belong to
```
ARMClient.exe get /{tenant}/users/{oid}/memberOf?api-version=1.42-previewInternal
```