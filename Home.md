In order to use the MVC extension for the MicroLite ORM framework, you need to reference it in your solution. The easiest way to do this is install it via NuGet (if you are unfamiliar with NuGet, it's a package manager for Visual Studio - visit [nuget.org](http://www.nuget.org/) for more information).

    Install-Package MicroLite.Extensions.Mvc

## Configuring the Extension

Register the action filters for the behaviour you want in your `FilterConfig` in the App_Start folder of your project:

```csharp
public static void RegisterGlobalFilters(GlobalFilterCollection filters)
{
    // this is part of ASP.NET and usually already added
    filters.Add(new ErrorHandlerAttribute());

    // Add the MicroLite filters you want to use in the following order:
    filters.Add(new ValidateModelNotNullAttribute());
    filters.Add(new ValidateModelStateAttribute());
    filters.Add(new AutoManageTransactionAttribute());
}
```

See the following pages for further details about the attributes:

* [ValidateModelNotNullAttribute](https://github.com/TrevorPilley/MicroLite.Extensions.Mvc/wiki/ValidateModelNotNullAttribute)
* [ValidateModelStateAttribute](https://github.com/TrevorPilley/MicroLite.Extensions.Mvc/wiki/ValidateModelStateAttribute)
* [AutoManageTransactionAttribute](https://github.com/TrevorPilley/MicroLite.Extensions.Mvc/wiki/AutoManageTransactionAttribute)

## Configure your Controllers

Finally, configure your controllers so that the extension can optionally manage the transaction for you.

See the [Controllers](https://github.com/TrevorPilley/MicroLite.Extensions.Mvc/wiki/Controllers) page for further details.

Also, check out the [MVC](http://microliteorm.wordpress.com/tag/mvc/) tag on the MicroLite Blog.