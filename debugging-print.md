# Debugging print
To consol log some valuable information about model observables, observers, subscription and notification, states_rebuilder offers:
* `StatesRebuilderDebug.printInjectedModel()` : Print registered models in the service locator
* `StatesRebuilderDebug.printObservers(StatesRebuilder observable)` : Print subscribed observers of an observable object
* `RM.debugPrintActiveRM` :If set to ture An informative message is printed in the consol, showing the model being sending the Notification,
* `RM.debugWidgetsRebuild` : Consol log information about the widgets that have just rebuild
