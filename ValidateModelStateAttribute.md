The `ValidateModelStateAttribute` validates the model state in a request and redirects to the view if it is invalid, it saves having to wrap all your methods with `if (ModelState.IsValid())`.

There are times when you may want to return a different model to the view than the one posted to the action so it is easy to opt out an action:

    [ValidateModelState(SkipValidation = true)] // will only affect the action it is applied to
    public ActionResult Edit(int id, Model model) { ... }