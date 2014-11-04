This illustrates how to call ARM(CSM) directly to setup continuous publishing from GitHub to your websites.

- Get OAuth access token from GitHub.  Visit [GitHub generate personal access token](https://github.com/settings/applications).

- Store it with Azure
```
CSMClient.exe put https://management.azure.com/providers/Microsoft.Web/sourceControls/GitHub?api-version=2014-06-01 -content:payload.json
```
Sample payload.json
```json
{
  "properties": {
    "token": "<your access token>",
  }
}
```


- See the list of stored access token
```
CSMClient.exe get https://management.azure.com/providers/Microsoft.Web/sourceControls?api-version=2014-06-01

CSMClient.exe get https://management.azure.com/providers/Microsoft.Web/sourceControls/GitHub?api-version=2014-06-01
```

- Setup continuous GitHub deployment to the site
```
CSMClient.exe put "https://management.azure.com/subscriptions/{subscription}/resourceGroups/{resourceGroup}/providers/Microsoft.Web/sites/{site}/sourceControls/web?api-version=2014-06-01" -content:payload.json
```
Sample payload.json
```json
{
  "properties": {
    "RepoUrl": "https://github.com/<user>/<repository>",
    "Branch": "master" (Optional)
  }
}
```

- Disconnect GitHub deployment from the site
```
CSMClient.exe delete "https://management.azure.com/subscriptions/{subscription}/resourceGroups/{resourceGroup}/providers/Microsoft.Web/sites/{site}/sourceControls/web?api-version=2014-06-01"
```
