## stream
It returns a new ReactiveModel that is subscribed to a stream from the state
```dart
fooReactiveModel.stream<Foo>(
  //
  (T state , StreamSubscription<dynamic> subscription) {
    //call a stream method from the state
    return state.yieldSomeThing();
    //If the state is subscribed to a stream you can cancel it, 
    subscription.cancel();
  }, 
  initialValue : fooInitialData
)
```
