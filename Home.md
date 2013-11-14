MicroLite.Extensions.Mvc is an extension to the MicroLite ORM Framework which allows simple integration of MicroLite within an ASP.NET MVC application. It can be installed via NuGet `Install-Package MicroLite.Extensions.Mvc`.

## Configuration

Load the extension in your application start-up:

    protected void Application_Start()
    {
        ... // common start-up, register routes etc.

        // Load extensions first
        Configure
           .Extensions() // If you are also using a logging extension, that should be loaded first.
           .WithMvc(MvcConfigurationSettings.Default);

        // Then create the session factory...
        Configure
           .Fluently()
           ...
    }

_If you don't want to use the defaults, set the properties on MvcConfigurationSettings explicitly_

    .WithMvc(new MvcConfigurationSettings { ... });

## Configuration Settings

The `MvcConfigurationSettings` class exposes properties which help define the behaviour of the extension.

* RegisterGlobalMicroLiteSessionAttribute - indicates whether to register a `MicroLiteSessionAttribute` in the `GlobalFilters.Filters` is one is not already registered (defaults to true).

## Controllers

The extension includes 2 controllers, `MicroLiteController` and `MicroLiteReadOnlyController` which define an `ISession` or `IReadOnlySession` property called `Session`. Since the base MVC controller class already defines a `Session` property, this has been redirected to a property called `HttpSession`.

    public class CustomerController : MicroLiteController // This will provide an ISession
    {
        ...
    }

    public class OrderController : MicroLiteReadOnlyController // This will provide an IReadOnlySession
    {
        ...
    }

If you don't want to or can't for some reason inherit from the MicroLite controllers, you can implement `MicroLite.Infrastructure.IHaveSession` or `MicroLite.Infrastructure.IHaveReadOnlySession` directly.

The `MicroLiteSessionAttribute` is an `ActionFilterAttribute` which specifies the connection name and transaction behavior. It will ensure that a new `ISession`/`IReadOnlySession` is created and assigned to the `Session` property of the controller before a method is called. It will also begin a transaction. Once the method has completed, it will either commit the transaction or if an exception was thrown within the method, it will roll the transaction back.

If you have a `MicroLiteSessionAttribute` registered in `GlobalFilters.Filters` (either by `.WithMvc()` or manually added), you can still override its behavior for a specific controller or action by applying the attribute directly to it. For example, if you want to opt out of the auto transaction management for an action, simply initialize the attribute and set the property to false.

    [MicroLiteSession(AutoManageTransaction = false)]
    public ActionResult Edit(int id, FormCollection collection)
    {
        ...
    }

Check out the [MVC](http://microliteorm.wordpress.com/tag/mvc/) posts on the MicroLite Blog for further information.