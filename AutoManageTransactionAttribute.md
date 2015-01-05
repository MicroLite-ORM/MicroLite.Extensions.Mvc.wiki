The `AutoManageTransactionAttribute` will ensure that a transaction is begun for the session provided to a controller if it inherits from `MicroLiteController`/`MicroLiteReadOnlyController` or implements `IHaveSession`/`IHaveReadOnlySession` prior to an action being called. It will then ensure that the transaction is either rolled back or committed depending on whether the action results in an exception being thrown or not.

There are times when you may want to manually manage the transaction so it is easy to opt out at either controller or action level:

    [AutoManageTransaction(AutoManageTransaction = false)] // will affect all actions in the controller
    public class CustomerController : MicroLiteController { ... }

    [AutoManageTransaction(AutoManageTransaction = false)] // will only affect the action it is applied to
    public ActionResult Edit(int id, Model model) { ... }