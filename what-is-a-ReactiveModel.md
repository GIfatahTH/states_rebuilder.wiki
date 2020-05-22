## What is a `ReactiveModel`
* It is an abstract class.
* In the framework of the observer pattern (or observable-observer couple), ReactiveModel is the observable part. Observer widgets can subscribe to it to be notified to the rebuild.
* It exposes the `state` getter and setter to mutate the state and notify observers.
* It offers `setState` method to perform more elaborate state mutation (futures and streams).
* It exposes four getters to track its state, (`isIdle`,` isWaiting`, `hasError`, and` hasData`).
* And much more ...


In `states_rebuilder`, you write your business logic part with pure dart classes, without worrying about how the UI will interact with it and when to get the notification.
`states_rebuilder` decorate your plain old dart class with a `ReactiveModel` model using the decorator pattern.

> **Intent of decorator pattern**    
> Adds new behaviors to objects by placing these objects inside special wrapper objects that contain the behaviors.

`ReactiveModel` decorates your plain old dart class with the following behaviors: 

The getters are : 
* **state**: returns the registered raw singleton of the model.
* **stateAsync** return the state as future.
* **connectionState** : It is of type `ConnectionState` (a Flutter defined enumeration). It takes three values:  
      1- `ConnectionState.none`: Before executing any method of the model.  
      2- `ConnectionState.waiting`: While waiting for the end of an asynchronous task.   
      3- `ConnectionState.done`: After running a synchronous method or the end of a pending asynchronous task.  
* **isIdle** : It's of bool type. it is true if `connectionState` is `ConnectionState.none`
* **isWaiting**: It's of bool type. it is true if `connectionState` is `ConnectionState.waiting`
* **hasError**: It's of bool type. it is true if the asynchronous task ends with an error.
* **error**: Is of type dynamic. It holds the thrown error.
* **hasData**: It is of type bool. It is true if the connectionState is done without any error.

The fields are:
* **joinSingletonToNewData** : It is of type dynamic. It holds data sent from a new reactive instance to the reactive singleton.
* **subscription** : it is of type `StreamSubscription<T>`. It is not null if you inject streams using `Inject.stream` constructor. It is used to control the injected stream.   

The methods are:
* **setState**: return a `Future<void>`. It is used to mutate the state and notify listeners after state mutation. 
   * setState works well with immutable and immutable state.
   * setState automatically handle async calls (futures or streams).
   * setState offers a clean interface to handle side effects.
* **future**: return a `ReactiveModel<T>`. It awaits for a future from the state, create a new ReactiveModel mode, notify observer with the ConnectionState status.
* **stream** return a `ReactiveModel<T>`. It listens to a stream from the state, create a new ReactiveModel model, subscribe to the stream and notify observers on data emitting.
* **onError** a global error handler callback.
* **whenConnectionState** Exhaustively switch over all the possible statuses of [connectionState]. Used mostly to return [Widget]s. It has four required parameters (`onIdle`, `onWaiting`, `onData` and `onError`).
* **restToIdle** used to reset the async connection state to `isIdle`.
* **restToHasData** used to reset the async connection state to `hasData`.
* **onData** a global on data handler callback.
* **listenToRM** A callBack that exposed the `ReactiveModel` instance. It is used to listen to the `ReactiveModel` outside the widget tree.

## Local and Global `ReactiveModel`

ReactiveModels are either local or global. 
In local `ReactiveModel`, the creation of the `ReactiveModel` and subscription and notification are all limited in one place (widget).
In Global `ReactiveModel`, the `ReactiveModel` is created once, and it is available for subscription and notification throughout all the widget tree.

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

### Global ReactiveModel (Injector)
There is no difference between local and global ReactiveModel, except that global ReactiveModels are available in the widget tree and local models are used for a limited part of the widget tree.

Regardless of the effectiveness of the state management solution, it must rely on a reliable dependency injection system.

`states_rebuilder` uses the service locator pattern for injecting dependencies using the` injector` with is a StatefulWidget. 

>**Intent of service locator pattern**   
>The purpose of the Service Locator pattern is to return the service instances on demand. This is useful for decoupling service consumers from concrete classes. It uses a central container which on request returns the request instance.


`states_rebuilder` uses the service locator pattern, in a way that makes it aware of the widget's lifecycle. This means that models are registered when needed in the `initState` method of a` StatefulWidget` and are unregistered when they are no longer needed in the `dispose` method.
Models once registered are available throughout the widget tree as long as the StatefulWidget that registered them is not disposed. The StatefulWidget used to register and unregister models is the `Injector` widget.


```dart
@immutable
class Counter {
  final int count;

  Counter(this.count);

  Future<Counter> increment() async {
    await fetchSomeThing();
    return Counter(count + 1);
  }
}

class MyApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    //We use Injector widget to provide a model to the widget tree
    return Injector(
      //inject a list of injectable
      inject: [Inject(() => Counter(0))],
      builder: (context) {
        return MaterialApp(
          home: Scaffold(
            appBar: AppBar(),
            body: Center(
              child: WhenRebuilder<Counter>(
                //Consume the ReactiveModel of the injected Counter model
                observe: () => RM.get<Counter>(),
                onIdle: () => Text('Tap to increment the counter'),
                onWaiting: () => Center(
                  child: CircularProgressIndicator(),
                ),
                onError: (error) => Center(child: Text('$error')),
                onData: (counter) {
                  return Text('${counter.count}');
                },
              ),
            ),
            floatingActionButton: FloatingActionButton(
              child: Icon(Icons.add),
              //The ReactiveModel of Counter is available any where is the widget tree.
              onPressed: () async => RM.get<Counter>().setSate(
                    (Counter currentState) => currentState.increment(),
                    catchError: true,
                  ),
            ),
          ),
        );
      },
    );
  }
}
```

To understand the principle of DI, it is important to consider the following principles:

1. `Injector` adds classes to the container of the service locator in` initState` and deletes them in the `dispose` state. This means that if `Injector` is removed and re-inserted in the widget tree, a new singleton is registered for the injected models. If you injected streams or futures using `Inject.stream` or `Inject.future` and when the `Injector` is disposed and re-inserted, the streams and futures are disposed and reinitialized by `states_rebuilder` and do not fear of any memory leakage.

2. You can use nested injectors. As the `Injector` is a simple StatefulWidget, it can be added anywhere in the widget tree. Typical use is to insert the `Injector` deeper in the widget tree just before using the injected classes.

3. Injected classes are registered lazily. This means that they are not instantiated after injection until they are consumed for the first time.

4. For each injected class, you can consume the registered instance using :
    * `Injector.get` to get the registered raw vanilla dart instance.
      ```dart
      final T model = Injector.get<T>()
      //If the model is registered with custom name :
      final T model = Injector.get<T>(name:'customName');
      ```
      > As a shortcut you can use:
      ```dart
      //feature add in version 1.15.0
      final T model = IN.get<T>() // IN stands for Injector
      ```
    * or the ReactiveModel wrapper of the injected instance using: 
      ```dart
      ReactiveModel<T> modelRM = Injector.getAsReactive<T>()
      ```
      As a shortcut you can use:
      ```dart
      ReactiveModel<T> modelRM = ReactiveModel<T>();
      // Or simply (add in version 1.15.0)
      ReactiveModel<T> modelRM = RM.get<T>();
      //I will use the latter, but the three are equivalent.
      //In tutorials you expect to find any of these.
      ```
  
5. Both the raw instance and the reactive instance are registered lazily, if you consume a class using only `Injector.get` and not` Injector.getAsReactive`, the reactive instance will never be instantiated.

6. You can register classes with concrete types or abstract classes. 

7. You can register under different devolvement environments. This can be done by the help of `Inject.interface` named constructor and by setting the environment flavor `Injector.env` before calling the runApp method. see example below.

That said: 
> It is possible to register a class as a singleton, as a lazy singleton or as a factory simply by choosing where to insert it in the widget tree.

* To save a singleton that will be available for all applications, insert the `Injector` widget in the top widget tree. It is possible to set the `isLazy` parameter to false to instantiate the injected class the time of injection.

* To save a singleton that will be used by a branch of the widget tree, insert the `Injector` widget just above the branch. Each time you get into the branch, a singleton is registered and when you get out of it, the singleton will be destroyed. Making a profit of the behavior, you can clean injected models by defining a `dispose()` method inside them and set the parameter `disposeModels` of the `Injector`to true.

It is important to understand that `states_rebuilder` caches two singletons.
* The raw singleton of the registered model, obtained using `Injector.get` (or IN.get) method.
* The reactive singleton of the registered model (the raw model decorated with reactive environment), obtained using `Injector.getAsReactive` of (RM.get).

For more details on the public interface of Injector [see here](#Injector), and further details on the dependency injections [see here](#Dependency-Injection).

Where to use Global or local ReactiveModel? 
To know what type of `ReactiveModel` to use, you just have to ask the following question: will I inform the widget to rebuild from other pages or widget, if it is, use the global ReactiveModel and in the other case use the local ReactiveModel to optimize the rebuild of the widget tree.
