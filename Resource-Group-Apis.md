- List Resource Groups
```
ARMClient.exe get /subscriptions/{subscription}/resourceGroups?api-version=2014-04-01
```

- Get Resource Group
```
ARMClient.exe get /subscriptions/{subscription}/resourceGroups/{resourceGroup}?api-version=2014-04-01
```

- Create Resource Groups
```
ARMClient.exe put /subscriptions/{subscription}/resourceGroups/{resourceGroup}?api-version=2014-04-01 "{location:'{location}'}"
```

- Delete Resource Group
```
ARMClient.exe delete /subscriptions/{subscription}/resourceGroups/{resourceGroup}?api-version=2014-04-01
```