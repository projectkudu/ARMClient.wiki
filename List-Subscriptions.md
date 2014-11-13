- List Subscriptions
```
CSMClient.exe get https://management.azure.com/subscriptions?api-version=2014-04-01
```

Note: this lists the subscription belonging to the current token tenant.  You can switch to different tenant by calling `CSMClient.exe token {tenant}`.  To see all the token tenants available, call `CSMClient.exe listcache`.

- Get Subscription
```
CSMClient.exe get https://management.azure.com/subscriptions/{subscription}?api-version=2014-04-01
```
