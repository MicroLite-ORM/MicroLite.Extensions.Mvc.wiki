The `AutoManageTransactionAttribute` will ensure that a transaction is begun for the session provided to a controller if it inherits from `MicroLiteController`/`MicroLiteReadOnlyController` or implements `IHaveAsyncSession`/`IHaveAsyncReadOnlySession` (.NET 4.5 + Mvc 4) `IHaveSession`/`IHaveReadOnlySession` (.NET 4.0 + MVC 4) prior to an action being called.

It will then ensure that the transaction is either rolled back or committed depending on whether the action results in an exception being thrown or not.

There are times when you may want to manually manage the transaction so it is easy to opt out at either controller or action level:

```csharp
// Will affect all actions in the controller
[AutoManageTransaction(AutoManageTransaction = false)]
public class CustomerController : MicroLiteController { ... }
```

```csharp
// Will only affect the action it is applied to
[AutoManageTransaction(AutoManageTransaction = false)]
public ActionResult Edit(int id, Model model) { ... }
```