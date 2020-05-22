## listenToRM
Listen to a ReactiveModel from outside the widget tree.It returns a callback for unsubscription.
```dart
fooReactiveModel.listenToRM((ReactiveModel<foo> reactiveModel){
  if(reactiveModel.hasError){
      //....
    }else if (reactiveModel.hasData){
      //...
    }
    //or you can use whenConnectionState
});
```
