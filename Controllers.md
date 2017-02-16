The easiest way to get started is to inherit your controller from the `MicroLiteController`.

This will give you a `Session` property which is an `IAsyncSession`.

```csharp
public class CustomerController : MicroLiteController
{
}
```

_(There is also a `MicroLiteReadOnlyController` if you only want access to an `IAsyncReadOnlySession`)_.

You can then use the Session to communicate with the database (_the example below is based upon all action filters being registered - hence the lack of null checks & model state validation code_):

```csharp
[HttpGet]
public async Task<ActionResult> Edit(int id)
{
    var customer = await this.Session.SingleAsync<Customer>(id);

    if (customer == null)
    {
        return this.HttpNotFound();
    }

    return this.View(model);
}
```

```csharp
[HttpPost]
public async Task<ActionResult> Edit(Customer customer)
{
    await this.Session.UpdateAsync(customer);

    return this.RedirectToAction("Index", new { Id = customer.Id });
}
```