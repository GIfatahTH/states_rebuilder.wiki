## Local and Global `ReactiveModel`

ReactiveModels are either local or global. 
In local `ReactiveModel`, the creation of the `ReactiveModel` and subscription and notification are all limited in one place (widget).
In Global `ReactiveModel`, the `ReactiveModel` is created once, and it is available for subscription and notification throughout all the widget tree.

  * [Local ReactiveModels](Local-ReactiveModels)
  * [Global ReactiveModel  (Injector)](Global-ReactiveModel-Injector)

Where to use Global or local ReactiveModel? 
To know what type of `ReactiveModel` to use, you just have to ask the following question: will I inform the widget to rebuild from other pages or widget, if it is, use the global ReactiveModel and in the other case use the local ReactiveModel to optimize the rebuild of the widget tree.
