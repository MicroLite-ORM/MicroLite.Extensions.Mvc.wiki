### .NET 4.5 + MVC 5

The `AutoManageTransactionAttribute` will ensure that an action is wrapped in a transaction if your controller inherits from `MicroLiteController`/`MicroLiteReadOnlyController` or implements `IHaveAsyncSession`/`IHaveAsyncReadOnlySession`.

### .NET 4.0 + MVC 4

The `AutoManageTransactionAttribute` will ensure that an action is wrapped in a transaction if your controller inherits from `MicroLiteController`/`MicroLiteReadOnlyController` or implements `IHaveSession`/`IHaveReadOnlySession`.

***

It will then ensure that the transaction is either rolled back or committed depending on whether the action results in an exception being thrown or not.

If you have registered an `AutoManageTransactionAttribute` in the global filters collection, there may be times when you may want to manually manage the transaction so it is easy to opt out per controller:

```csharp
// Will affect all actions in the controller
[AutoManageTransaction(AutoManageTransaction = false)]
public class CustomerController : MicroLiteController { ... }
```

or per action:

```csharp
// Will only affect the action it is applied to
[AutoManageTransaction(AutoManageTransaction = false)]
public ActionResult Edit(int id, Model model) { ... }
```