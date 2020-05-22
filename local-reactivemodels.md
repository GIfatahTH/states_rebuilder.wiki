### Local ReactiveModels

Let's start by creating the simplest counter app ever created.

```dart
class MyApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      //StateBuilder is used to subscribe to ReactiveModel
      home: StateBuilder<int>(
        //Creating a local ReactiveModel that decorates an integer value
        //with initial value of 0
        observe: () => RM.create<int>(0),
        //The builder exposes the BuildContext and the instance of the created ReactiveModel
        builder: (context, counterRM) {
          return Scaffold(
            appBar: AppBar(),
            body: Center(
              //use the state getter to get the latest state stored in the ReactiveModel
              child: Text('${counterRM.state}'),
            ),
            floatingActionButton: FloatingActionButton(
              child: Icon(Icons.add),
              //get and increment the value of the counterRM.
              //on mutating the state using the state setter the observers are automatically notified
              onPressed: () => counterRM.state++,
            ),
          );
        },
      ),
    );
  }
}
```
* The Observer pattern:
    * `StateBuilder` widget is one of four observer widgets offered by `states_rebuilder` to subscribe to a `ReactiveModel`.
    *  in `observer` parameter we created and subscribed to a local `ReactiveModel` the decorated an integer value with an initial value of 0.
        With states_rebuilder we can create ReactiveModels form primitives, pure dart classes, futures or streams:
        ```dart
        //create for objects
        final fooRM = RM.create<Foo>(Foo());
        //create from Future
        final futureRM = RM.future<T>(myFuture);
        //create from stream
        final streamRM = RM.stream<T>(myStream);
        //the above statement are shortcuts of the following 
        final fooRM = ReactiveModel<Foo>.create(Foo());
        final futureRM = ReactiveModel<T>.future(futureRM);
        final streamRM = ReactiveModel<T>.stream(streamRM);
        ```
    * The `builder` parameter exposes the `BuildContext` and the the created instance of the `ReactiveModel`.
    * To notify the subscribed widgets (we have one `StateBuilder` here), we just incremented the value of the `counterRM`
        ```dart
        onPressed: () => counterRM.state++,
        ```
* The decorator pattern:
    * `ReactiveModel` decorates a primitive integer of 0 initial value and adds the following functionality:
        * The 0 is an observable `ReactiveModel` and widget can subscribe to it.
        * The `state` getter and setter to increment the 0 and notify observers

In the example above, the rebuild is not optimized, because the entire `Scaffold` is rebuilt so as to change only a small text in the center of the screen.

Let's optimize the rebuild and introduce the concept of `ReactiveModel` keys (`RMKey`).

```dart
class MyApp extends StatelessWidget {
  //define a ReactiveModel model key of type int and optional initial value
  final RMKey counterRMKey = RMKey<int>(0);
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: Scaffold(
        appBar: AppBar(),
        body: Center(
          //Now StateBuilder wraps only the Text Widget
          child: StateBuilder<int>(
              observe: () => RM.create<int>(0),
              //associate this StateBuilder to the defined key
              rmKey: counterRMKey,
              builder: (context, counterRM) {
                return Text('${counterRM.state}');
              }),
        ),
        floatingActionButton: FloatingActionButton(
          child: Icon(Icons.add),
          //increment the counter value and notify observers using the ReactiveModel key
          onPressed: () => counterRMKey.state++,
        ),
      ),
    );
  }
}
```

In the similar manner  on how a global key is used in Flutter, we use the `ReactiveModel` key to control a local `ReactiveModel` outside the builder method of the widget where it is first created.

First, we instantiate an RMKey:

```dart
final RMKey counterRMKey = RMKey<int>(0);
```
Unlike Flutter global keys, you don't need to use `StatefulWidget`, because in `states_rebuilder` the state of `RMKey` is preserved even after the widget rebuilding.

The next step is to associate the `RMKey` with a `ReactiveModel`, as is done via the `rmKey` parameter of the `StateBuilder` widget.

`RMKey` has all the functionality of the `ReactiveModel` associated with it. You can call `setState`, get the `state` and its status.

```dart
onPressed: () => counterRMKey.state++,
```
For more details on `RMKey` see here. [1.15.0 update](changelog/v-1.15.0.md)

As I said, "ReactiveModel" is a decorator on an object. Among the added features, there is the possibility to track the asynchronous status of the state.
Let's see with an example:

Here I use an immutable object, but keep in mind that states_rebuild works the same way with mutable objects.


```dart
//create an immutable object
@immutable
class Counter {
  final int count;

  Counter(this.count);

  Future<Counter> increment() async {
    //simulate a delay
    await Future.delayed(Duration(seconds: 1));
    //simulate an error
    if (Random().nextBool()) {
      //Just throw the error, and states_rebuilder take care of it.
      throw Exception('A Custom Message');
    }
    return Counter(count + 1);
  }
}

class MyApp extends StatelessWidget {
  //use a RMKey of type Counter
  final counterRMKey = RMKey<Counter>();
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: Scaffold(
        appBar: AppBar(),
        body: Center(
          //WhenRebuilder is a widget that is used to subscribe to an observable model.
          //It exhaustively goes through the four possible status of the state to force you to define the corresponding widget.
          child: WhenRebuilder<Counter>(
            observe: () => RM.create(Counter(0)),
            rmKey: counterRMKey,
            //Before any action
            onIdle: () => Text('Tap to increment the counter'),
            //While waiting for and asynchronous task to end
            onWaiting: () => Center(
              child: CircularProgressIndicator(),
            ),
            //If the asynchronous task ends with error
            onError: (error) => Center(child: Text('$error')),
            //If data is available
            onData: (counter) {
              return Text('${counter.count}');
            },
          ),
        ),
        floatingActionButton: FloatingActionButton(
          child: Icon(Icons.add),
          //We use setState to change the Counter state and notify observers
          //setState exposes the currentState as parameter
          onPressed: () async => counterRMKey.setState(
            (currentCounterState ) => currentCounterState.increment(),
            //set catchError to true
            catchError: true,
          ),
        ),
      ),
    );
  }
}
```
`WhenRebuilder` is the second observer widget after` StateBuilder`. It helps you to define the corresponding view for each of the four state states (`onIdle`,` onWaiting`, `onError` and` onData`).

Notice that we used `setState` method to mutate the state. If you use `setState`, `states_rebuilder` automatically handles the asynchronous event for you. 
* This is the rule if you want to change the state synchronously, use the `state` setter:
```dart
counterRMKey.state = await counterRMKey.state.increment();
```
whereas if you want to let `states_rebuilder` handle the asynchronous events use `setState`:
```dart
counterRMKey.setState(
  (currentCounterState) => currentCounterState.increment(),
  catchError: true,
),
```
Later in this readme, I will talk about error handling with `states_rebuilder`. Here, I just want to show you how simple error handling is with `states_rebuilder`.
Let's take the last example and imagine an actual scenario where we want to keep the value of the counter in a database. We want to instantly display the incremented counter and call an asynchronous method in the background to store the counter. If an error is raised, we want to go back to the last value of the counter and display a SnackBar informing us of the error.

```dart
@immutable
class Counter {
  final int count;

  Counter(this.count);

  //Use stream generator instead of future
  Stream<Counter> increment() async* {
    //Yield the new counter state
    //states_rebuilder rebuilds the UI to display the new state
    yield Counter(count + 1);
    try {
      await fetchSomeThing();
    } catch (e) {
      //If an error, yield the old state
      //states_rebuilder rebuilds the UI to display the old state
      yield this;
      //We have to throw the error to let states_rebuilder handle the error
      throw e;
    }
  }
}

class MyApp extends StatelessWidget {
  final counterRMKey = RMKey<Counter>();
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: Scaffold(
        appBar: AppBar(),
        body: Center(
          child: StateBuilder<Counter>(
            observe: () => RM.create(Counter(0)),
            rmKey: counterRMKey,
            builder: (context, counterRM) {
              return Text('${counterRM.state.count}');
            },
          ),
        ),
        floatingActionButton: Builder(builder: (context) {
          return FloatingActionButton(
            child: Icon(Icons.add),
            onPressed: () async {
              //invoking the setSate method from the ReactiveModel.
              //states_rebuild subscribe to the stream and rebuild the observer widget whenever the stream emits
              counterRMKey.setState(
                (c) => c.increment(),
                onError : (context, error) {
                  //side effects here
                  Scaffold.of(context).showSnackBar(
                    SnackBar(
                      content: Text('$error.message'),
                    ),
                  );
                },
              );
            },
          );
        }),
      ),
    );
  }
}
```
`states_rebuild` automatically subscribe to a stream and unsubscribe from it if the StateBuilder is disposed of. 

For more realistic example on immutable state management see here. [1.15.0 update](changelog/v-1.15.0.md)

Local `ReactiveModel` are the first choice when dealing with flutter's Input and selections widgets (Checkbox, Radio, switch,...), 
here is an example of Slider :
```dart
StateBuilder<double>(
  observe: () => RM.create(0),
  builder: (context, sliderRM) {
    return Slider(
      value: sliderRM.state,
      onChanged: (value) {
        sliderRM.state = value;
      },
    );
  },
),
```
