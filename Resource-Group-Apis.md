- List Resource Groups
```
ARMClient.exe get https://management.azure.com/subscriptions/{subscription}/resourceGroups?api-version=2014-04-01
```

- Get Resource Group
```
ARMClient.exe get https://management.azure.com/subscriptions/{subscription}/resourceGroups/{resourceGroup}?api-version=2014-04-01
```

- Create Resource Groups
```
ARMClient.exe put https://management.azure.com/subscriptions/{subscription}/resourceGroups/{resourceGroup}?api-version=2014-04-01 "{location:'{location}'}"
```

- Delete Resource Group
```
ARMClient.exe delete https://management.azure.com/subscriptions/{subscription}/resourceGroups/{resourceGroup}?api-version=2014-04-01
```