### 4.0.1
Released: 14th November 2013

* Updated copyright notices

***

### 4.0.0
Released: 24th Aug 2013

Built against MicroLite 4.0.0

***

### 3.1.1
Released: 22nd May 2013

* [#14 - Do not throw exception in OnActionExecuting if controller does not implement IHaveSession/IHaveReadOnlySession](https://github.com/TrevorPilley/MicroLite.Extensions.Mvc/issues/14)

***

### 3.1.0
Released: 21st May 2013

* Built against MicroLite 3.1.1
* [#12 - Simplify use of extension by registering action filter](https://github.com/TrevorPilley/MicroLite.Extensions.Mvc/issues/12)

***

### 3.0.0
Released: 6th January 2013

* Built against MicroLite 3.0.0

***

### 2.1.2
Released: 22nd November 2012

* Fixed typo in XML comment for ConfigureExtensions.WithMvc method.

***

### 2.1.1
Released: 11th November 2012

* Built against MicroLite 2.1.0

***

### 2.0.0
Released: 18th September 2012

* Built against MicroLite 2.0.0

***

### 1.2.2
Released: 7th August 2012

**Changes**
* Fixed Issue #6 - If AutoManageTransaction is set to false, no session is opened for the controller.
* Fixed Issue #7 - OnActionExecuted should still dispose of session even if AutoManageTransaction is false

***

### 1.2.1
Released: 25th July 2012

**Changes**
* Fixed Issue #2 - Allow specifying IsolationLevel in MicroLiteSessionAttribute. _If specified, the isolation level will be used when the transaction is started if AutoManageTransaction is set to true (see #5)._
* Fixed Issue #4 - Update the exception messages thrown by the MicroLiteAttribute. _All exception messages have been improved along with the common reason for them occurring and how to resolve it._
* Fixed Issue #5 - Add a property to MicroLiteAttribute to opt out of auto enlisting and committing transactions. _Added an AutoManageTransaction property to the attribute, defaults to true but if set to false it will not automatically begin and commit/roll-back a transaction. It will still ensure that an `ISession` is opened and set on the `controller.Session` property if set to false._

***

### 1.2.0
Released: 14th July 2012

* Built against MicroLite 1.2.1

***

### 1.1.0
Released: 1st July 2012

* Built against MicroLite 1.2.0

***

### 1.0.0
Released: 27th June 2012

**Changes**
* Fixed issue #1 - MicroLiteSessionAttribute should use single ISessionFactory if no connection name supplied.

***

### _1.0.0-alpha_
Released: 20th June 2012

Initial build for .net 4.0 (Full)