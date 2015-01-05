In order to use the MVC extension for the MicroLite ORM framework, you need to reference it in your solution. The easiest way to do this is install it via NuGet (if you are unfamiliar with NuGet, it's a package manager for Visual Studio - visit [nuget.org](http://www.nuget.org/) for more information).

    Install-Package MicroLite.Extensions.Mvc

## Configuring the Extension

Register the action filters for the behaviour you want in your `FilterConfig` in the App_Start folder of your project:

    public static void RegisterGlobalFilters(GlobalFilterCollection filters)
    {
        filters.Add(new ErrorHandlerAttribute()); // this is part of ASP.NET and usually already added

        // Add the MicroLite filters in the following order (only add the ones you want)
        filters.Add(new ValidateModelNotNullAttribute());
        filters.Add(new ValidateModelStateAttribute());
        filters.Add(new MicroLiteSessionAttribute("ConnectionName"));
        filters.Add(new AutoManageTransactionAttribute());
    }

Create a `MicroLiteConfig` class in your App_Start folder using the following template:

    public static class MicroLiteConfig
    {
        public static void ConfigureConnection()
        {
            // Create session factories for any connections
            Configure
                .Fluently()
                .For...Connection("ConnectionName")
                .CreateSessionFactory();
        }

        public static void ConfigureExtensions()
        {
            // Load any MicroLite extensions
            Configure
                .Extensions() // if you are also using a logging extension, register it first
                .WithMvc();
        }
    }

Call the `MicroLiteConfig` from the application start method in your Global.asax:

    protected void Application_Start()
    {
        // Register routes, bundles etc
        FilterConfig.RegisterGlobalFilters(GlobalFilters.Filters);
        RouteConfig.RegisterRoutes(RouteTable.Routes);
        ...

        // Always configure extensions before connections.
        MicroLiteConfig.ConfigureExtensions();
        MicroLiteConfig.ConfigureConnection();
    }

Check out the [Controllers](https://github.com/TrevorPilley/MicroLite.Extensions.Mvc/wiki/Controllers) page and the attribute pages for further information.