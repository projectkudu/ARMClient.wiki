This illustrates how to call ARM directly to setup continuous publishing from GitHub to your websites.

- Get OAuth access token from GitHub.  Visit [GitHub generate personal access token](https://github.com/settings/applications).

- Store it with Azure
```
ARMClient.exe put /providers/Microsoft.Web/sourceControls/GitHub?api-version=2014-11-01 @payload.json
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
ARMClient.exe get /providers/Microsoft.Web/sourceControls?api-version=2014-11-01

ARMClient.exe get /providers/Microsoft.Web/sourceControls/GitHub?api-version=2014-11-01
```

- Setup continuous GitHub deployment to the site
```
ARMClient.exe put /subscriptions/{subscription}/resourceGroups/{resourceGroup}/providers/Microsoft.Web/sites/{site}/sourceControls/web?api-version=2014-11-01 @payload.json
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
ARMClient.exe delete /subscriptions/{subscription}/resourceGroups/{resourceGroup}/providers/Microsoft.Web/sites/{site}/sourceControls/web?api-version=2014-11-01
```
