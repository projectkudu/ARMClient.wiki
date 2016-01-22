#### Check if hostname is available
```
ARMClient.exe get "/subscriptions/%sub%/providers/Microsoft.Web/ishostnameavailable?subDomain=%sitename%&isFQDN=true&api-version=2015-02-01"

ARMClient.exe get "/subscriptions/%sub%/providers/Microsoft.Web/ishostnameavailable/%sitename%?isFQDN=true&api-version=2015-02-01"

ARMClient.exe get "/subscriptions/%sub%/providers/Microsoft.Web/ishostnameavailable?subDomain=%siteFQDN%&api-version=2015-02-01"

ARMClient.exe get "/subscriptions/%sub%/providers/Microsoft.Web/ishostnameavailable/%siteFQDN%?api-version=2015-02-01"
```

#### Check if publishing username is available
```
ARMClient.exe get "/subscriptions/%sub%/providers/Microsoft.Web/isusernameavailable?name=%name%&api-version=2015-02-01"
```
