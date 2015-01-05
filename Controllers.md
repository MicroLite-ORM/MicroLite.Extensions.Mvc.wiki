The easiest way to get started is to inherit your controller from the `MicroLiteController`. This will give you a `Session` property which is an `IAsyncSession` (.NET 4.5 + MVC 5) or `ISession` (.NET 4.0 + MVC 4).

    public class CustomerController : MicroLiteController
    {
    }

You can then use the Session to communicate with the database (note all example here assume you are using the [AutoManageTransactionAttribute](https://github.com/TrevorPilley/MicroLite.Extensions.Mvc/wiki/AutoManageTransactionAttribute))

### .NET 4.5 + MVC 5 Examples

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

    [HttpPost]
    public async Task<ActionResult> Edit(Customer customer)
    {
        await this.Session.UpdateAsync(customer);

        return this.RedirectToAction("Index", new { Id = customer.Id });
    }

### .NET 4.0 + MVC 4 Examples

    [HttpGet]
    public ActionResult Edit(int id)
    {
        var customer = this.Session.Single<Customer>(id);

        if (customer == null)
        {
            throw new ArgumentException("Customer not found");
        }

        return this.View(model);
    }

    [HttpPost]
    public ActionResult Edit(Customer customer)
    {
        this.Session.Update(customer);

        return this.RedirectToAction("Index", new { Id = customer.Id });
    }