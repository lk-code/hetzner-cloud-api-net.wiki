## install the library via NuGet

### in Visual Studio
open the NuGet-Manager for your project and search for "hetznercloudapi" and install the lbrary.

### NuGet-CLI
```
PM> Install-Package hetznercloudapi -Version 1.0.3
```

#### View the package on NuGet
[https://www.nuget.org/packages/hetznercloudapi/](https://www.nuget.org/packages/hetznercloudapi/)

## initialize in your project

goto the primary init-method in your project and the following line:

```
lkcode.hetznercloudapi.Core.ApiCore.ApiToken = "YOUR_API_TOKEN";
```