Welcome to the MicroLite.Extensions.Mvc wiki!

## _Ok, what is it?_
MicroLite.Extensions.Mvc is an extension to the MicroLite ORM Framework which allows simple integration of MicroLite within an ASP.NET MVC application.

## _Great! how do I use it?_
In order to use the MVC extensions, you first need to install it via NuGet `Install-Package MicroLite.Extensions.Mvc`.

You can then load the extension in your application start-up:

    protected void Application_Start()
    {
        ... // common mvc startup, register routes etc.

        // Load the extension for mvc
        Configure
           .Extensions() // If you are also using a logging extension, that should be loaded first.
           .WithMvc();

        // Create the session factory...
        Configure
           .Fluently()
           ...
    }

As of version 3.1.0 of the extension, the `MicroLiteSessionAttribute` will be registered in the global filters by default. If you _do not_ want this to happen, use the overload `.WithMvc(registerGlobalFilter: false)`.

The extension includes a controller `MicroLiteController` which defines an `ISession` proeprty called `Session`, since the base controller class already defines a `Session` property, this has been redirected to a property called `HttpSession`. Inherit your controllers from `MicroLiteController`.

    public class CustomerController : MicroLiteController
    {
        ...
    }

The extension also includes an `ActionFilterAttribute` called `MicroLiteSessionAttribute`. This can be applied to specific methods on your controller if only certain actions require an `ISession` or to the controller class if all methods require an `ISession`.

    [HttpPost]
    [MicroLiteSession]
    public ActionResult Edit(int id, FormCollection collection)
    {
        ...
    }

or

    [MicroLiteSession]
    public class CustomerController : MicroLiteController

The attribute will ensure that a new `ISession` is created and assigned to the `Session` property of the controller before a method is called. It will also begin a transaction. Once the method has completed, it will either commit the transaction or if an exception was thrown within the method, it will roll the transaction back.

If you want to opt out of the auto transaction management, simply initialize the attribute and set the property to false.

    [MicroLiteSession(AutoManageTransaction = false)]

Check out the [MVC](http://microliteorm.wordpress.com/tag/mvc/) posts on the MicroLite Blog for further information.