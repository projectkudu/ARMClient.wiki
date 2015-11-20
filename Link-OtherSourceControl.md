Besides GitHub, we do support deployments from other providers (below).   The apis are the same as linking with [GitHub](https://github.com/projectKudu/ARMClient/wiki/Setup-GitHub-publishing-to-Site).   The only difference is `RepoUrl` for each providers.

- Setup continuous deployment
```
ARMClient.exe put /subscriptions/{subscription}/resourceGroups/{resourceGroup}/providers/Microsoft.Web/sites/{site}/sourceControls/web?api-version=2014-11-01 @payload.json
```
Sample payload.json for <b>GitHub</b>
```json
{
  "properties": {
    "RepoUrl": "https://github.com/<user>/<repository>"
  }
}
```

Sample payload.json for <b>Bitbucket</b>
```json
{
  "properties": {
    "RepoUrl": "https://bitbucket.org/<user>/<repository>"
  }
}
```

Sample payload.json for <b>Dropbox</b>
```json
{
  "properties": {
    "RepoUrl": "https://www.dropbox.com/home/Apps/Azure/<folder>"
  }
}
```

Sample payload.json for <b>OneDrive</b>
```json
{
  "properties": {
    "RepoUrl": "https://api.onedrive.com/v1.0/drive/special/approot:/<folder>"
  }
}
```

Sample payload.json for <b>VSO</b> (Visual Studio Online)
```json
{
  "properties": {
    "RepoUrl": "https://<account>.visualstudio.com/DefaultCollection/_git/<project>"
  }
}
```
