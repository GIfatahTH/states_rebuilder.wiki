Each ReactiveModel has a creation function.
## Global ReactiveModel:
Global ReactiveModel are injected using the Injector widget.
```dart
Injector(
    inject: [Inject(()=> Model())],
    builder : (context){
        ....
    }
)
```
The creation function is `()=> Model()`.

You can at any time reinitialize or refresh the injected instance.

Let's take the simple counter app:

```dart
Injector(
    inject: [Inject<int>(()=> 0)],
    builder : (context){
        return StateBuilder(
            observer : ()=> RM.get<int>(),
            builder: (context, counterRM){
                return RaisedButton(
                    child : Text('${counterRM.state}'),
                    onPressed : (){
                        if(counterRM.state <= 10){
                            counterRM.state++;
                            return;
                        }
                        //when counter is greater 10,
                        //the counter is reset to 0 and to the idle state
                        counterRM.refresh()
                    }
                )
            }
        )
    }
)
```

## Local ReactiveModel:
* `RM.create(0)`, `RM.future(myFuture)` and `RM.stream(myStream)`  : Here the `zero`, `myFuture`, `myStream` values hide the creation function.
```dart
RM.create(0).refresh() // reset to initialValue
RM.future(myFuture).refresh() // restart the future and await for it.
RM.stream(myStream).refresh() // Unsubscribe form the stream and create a new one and subscribe to it.
```

## useful use case (dependent classes)
In user-based app, the whole app dependents on the authenticated user.

Let's take this simple example
```dart
class User {
  final String userName;
  User(this.userName);
}

class Counter {
  //The Counter class depends on the logged user.
  Counter({this.userName});
  final String userName;
  String get userCounter => '$userName has $counter counts';
  int counter = 0;
  void increment() {
    counter++;
  }
}
```

```dart

class MyApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Injector(
      inject: [
        Inject(
          () => User('Joe'),
        ),
        Inject(
          () => Counter(
            //Counter take the logged userName from the constructor.
            //The Counter class must be updated each time a new user is logged in.
            userName: IN.get<User>().userName,
          ),
        ),
      ],
      builder: (_) {
        return MaterialApp(
          home: Scaffold(
            appBar: AppBar(
              title: Text(IN.get<User>().userName),
              actions: [
                IconButton(
                  onPressed: () {
                    RM.get<User>().setState(
                          (s) => User('Foo'),
                          //onData we refresh the Counter to use Foo user.
                          onData: (_, __) => RM.get<Counter>().refresh(),
                          silent: true,
                        );
                  },
                  icon: Icon(Icons.cached),
                )
              ],
            ),
            body: Column(
              children: [
                StateBuilder<Counter>(
                  observe: () => RM.get(),
                  builder: (context, counterRM) {
                    return Text('${counterRM.state.userCounter}');
                  },
                ),
                RaisedButton(
                  onPressed: () {
                    RM.get<Counter>().setState((s) => s.increment());
                  },
                  child: Text('increment'),
                )
              ],
            ),
          ),
        );
      },
    );
  }
}
```