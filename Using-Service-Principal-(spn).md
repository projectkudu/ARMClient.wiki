Follow [this blog](http://blog.davidebbo.com/2014/12/azure-service-principal.html) to create a service principal account on Azure.
Make sure to add the Service Principal as an `RBAC` user to whatever you want to manage. That could be `Subscription`, `ResourceGroup`, or even just 1 site. 
You can either add the `RBAC` user using `PowerShell` or [using `ARMClient` itself](https://github.com/projectKudu/ARMClient/wiki/Rbac-Policy-Apis)

once you have that, you can run 

```
 ARMClient.exe spn [tenant] [appId] [appKey]
```
