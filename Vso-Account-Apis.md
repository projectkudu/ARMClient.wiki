- List accounts
```
ARMClient.exe get "https://app.vssps.visualstudio.com/_apis/accounts?api-version=1.0&ownerid=%vsoprofileid%"
```

Note: vsoprofileid is from [profile's](https://github.com/projectKudu/ARMClient/wiki/Vso-Profile-Apis) id.

- Get account
```
ARMClient.exe get "https://app.vssps.visualstudio.com/_apis/accounts/%vsoaccountid%?api-version=1.0"
```