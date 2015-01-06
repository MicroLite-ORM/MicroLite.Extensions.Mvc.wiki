The `MicroLiteSessionAttribute` will ensure that an `ISession` or `IReadOnlySession` is opened and assigned to your controller if it inherits from `MicroLiteController`/`MicroLiteReadOnlyController` or implements `IHaveAsyncSession`/`IHaveAsyncReadOnlySession` (.NET 4.5 + Mvc 4) `IHaveSession`/`IHaveReadOnlySession` (.NET 4.0 + MVC 4) prior to an action being called.

It will then ensure that the session is disposed of after the action has been called. When constructed, it requires the name of the connection the session should be opened for.

_NOTE: If you use an IOC container to manage sessions, then you do not need to use the MicroLiteSessionAttribute._