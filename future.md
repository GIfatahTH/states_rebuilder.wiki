## future
It returns a new ReactiveModel that is awaiting for a future from the state

```dart
fooReactiveModel.future<Foo>(
  //
  (T state , Future<T> stateAsync) {
    //call a future method from the state
    return state.fetchSomeThing();
    //If the state is waiting for an already fired future, 
    //we can await for it
    return stateAsync.then((T data){
      data.fetchSomeThing();
    });
  }, 
  
  initialValue : fooInitialData
)
```
