
# Table of Contents <!-- omit in toc --> 
- [ReactiveStatelessWidget and OnReactive](#reactivestatelesswidget-and-onreactive)
- [OnBuilder](#onbuilder)
- [Child](#child) 
- [TopAppWidget](#TopAppWidget)
- [On.future](#On.future)
- [futureBuilder](#futureBuilder)
    - [future](#future)
    - [onWaiting](#onWaiting)
    - [onError](#onError)
    - [onData](#onData)
    - [dispose](#dispose)
    - [sideEffects](#sideeffects)
- [streamBuilder](#streamBuilder)

<<<<<<< HEAD
## ReactiveStatelessWidget and OnReactive

The simplest way to listen to an injected state and rebuild a part of the widget tree, is to use `ReactiveStatelessWidget` instead of `StatelessWidget`.

This is the default flutter counter app written to use `ReactiveStatelessWidget`.

```dart
void main() {
  runApp(MyApp());
}

class MyApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Flutter Demo',
      theme: ThemeData(
        primarySwatch: Colors.blue,
      ),
      home: MyHomePage(title: 'Flutter Demo Home Page'),
    );
  }
}
=======
## listenTo
* NOTE: The `On<Widget>((){ }).listenTo` may be deprecated in further releases. Please consider to use new `OnBuilder()`.

```dart
//Extension on `On` object
Widget On<Widget>((){ }).listenTo<T>(
    Injected<T> inject, {
    On<void>? onSetState, 
    On<void>? onAfterBuild, 
    void Function()? initState, 
    void Function()? dispose, 
    void Function(_StateBuilder<T>)? didUpdateWidget, 
    bool Function(SnapState<T>?)? shouldRebuild, 
    Object? Function()? watch, 
    Key? key
  }
)
```
From version 4.4.0, a new `OnBuilder` widget is introduced to replace `On<Widget>((){ }).listenTo`, in order to get a better development experience and performance.

```dart
//Extension on `On` object
Widget OnBuilder(
    listenTo: injected,
    onBuilder: On((){ })),
    sideEffects: SideEffects(
        On<void>? onSetState, 
        On<void>? onAfterBuild, 
        void Function()? initState, 
        void Function()? dispose, 
    )
    bool Function(SnapState<T>?)? shouldRebuild, 
    Object? Function()? watch, 
    Key? key,
)
```


### On((){ })
It is the part that will render in the widget tree. `On` class has many named constructor that allows for better control on when to rebuild the widget.
```dart
final model = RM.inject(()=> Model());

// in the widget tree.

//On() constructor: the widget is rebuilt for each notification regardless its state status
On(()=> MyWidget()).listenTo(model);


//On.data() constructor: the widget is rebuild only if notification has `hasData` state status
On.data(()=> MyWidget()).listenTo(model);


//On.waiting() constructor: the widget is rebuild only if notification has `isWaiting` or `hasData` state status
On.waiting(()=> MyWidget()).listenTo(model);

//On.error() constructor: the widget is rebuild only if notification has `hasError` or `hasData` state status
On.error((err, refresh)=> MyWidget()).listenTo(model);


//On.all() constructor: for each state status there is a corresponding widget to render
On.all(
    onIdle: ()=> Text('Idle'),
    onWaiting: ()=> Text('Waiting..'),
    onError: (err, refresh) => Text('Error'),
    onData: ()=> MyWidget(),
).listenTo(model);
>>>>>>> af94ca72fafa7fb51f17566a6142a5fc35a4bb9c

//We use ReactiveStatelessWidget
class MyHomePage extends ReactiveStatelessWidget {
  MyHomePage({Key? key, required this.title}) : super(key: key);
  final String title;

  static final _counter = 0.inj();

<<<<<<< HEAD
  static void _incrementCounter() {
    _counter.state++;
  }
=======
//This widget subscribe to the `stateAsync` of the injected model.
//This is a one-time subscription of the onWaiting and onError and 
//ongoing subscription of onData
On.future<F>(
    onWaiting: ()=> Text('Waiting..'),
    onError: (error, refresher) => Text('Error'),//Future can be reinvoked
    onData: (data)=> MyWidget(),
).listenTo(model);
```

# Definition of Parameters:
### onSetState
Use for side effects to be called after notification and just before widget rebuild. It take an `On` object.
```dart
On(
 ()=> MyWidget()
).listenTo(
   model,
   onSetState: On.error(
       (err)=> //show snack bar or navigate to an other page
   )
);
>>>>>>> af94ca72fafa7fb51f17566a6142a5fc35a4bb9c

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: Text(title),
      ),
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: <Widget>[
            Text(
              'You have pushed the button this many times:',
            ),
            Text(
              '${_counter.state}',
              style: Theme.of(context).textTheme.headline4,
            ),
          ],
        ),
      ),
      floatingActionButton: FloatingActionButton(
        onPressed: _incrementCounter,
        tooltip: 'Increment',
        child: Icon(Icons.add),
      ),
    );
  }

  //Hooks you can override to trigger side effects.
  @override
  void didMountWidget() {
    ///Called when the widget is first inserted in the widget tree
  }
  @override
  void didUnmountWidget() {
    ///Called when the widget is  removed from the widget tree
  }
  @override
  void didNotifyWidget(SnapState<dynamic> snap) {
    ///Called when the widget is notified to rebuild, it exposes the SnapState of
    ///the state that emits the notification
  }
  @override
  bool shouldRebuildWidget(
      SnapState<dynamic> oldSnap, SnapState<dynamic> currentSnap) {
    ///Condition on when to rebuild the widget, it exposes the old and the new
    ///SnapState of the the state that emits the notification.
    return true;
  }
  @override
  void didAddObserverForDebug(List<InjectedBaseState> observers) {
    ///Called in debug mode only when an state is added to the list of listeners
  }
}
```

Any injected state when consumed, will look up the widget tree for the nearest `ReactiveStatelessWidget` and register it to rebuild when the state changes.

Notice in the above example, that the hole Scaffold will rebuild. To limit the rebuild to the Text widget only we can simply use `OnReactive` widget.

```dart
//We use StatelessWidget
class MyHomePage extends StatelessWidget {
  MyHomePage({Key? key, required this.title}) : super(key: key);
  final String title;

  static final _counter = 0.inj();

  void _incrementCounter() {
    _counter.state++;
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: Text(title),
      ),
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: <Widget>[
            Text(
              'You have pushed the button this many times:',
            ),
            //We use OnReactive to limit the rebuild to this Text Widget
            OnReactive(
              () => Text(
                '${_counter.state}',
                style: Theme.of(context).textTheme.headline4,
              ),
            ),
          ],
        ),
      ),
      floatingActionButton: FloatingActionButton(
        onPressed: _incrementCounter,
        tooltip: 'Increment',
        child: Icon(Icons.add),
      ),
    );
  }
}
```

[See more details on OnReactive api](on_reactive_api)

## OnBuilder

With `ObBuilder` you can explicitly listen to one or many injected state.

Here is the same example written using `OnBuilder`.

```dart
class MyHomePage extends StatelessWidget {
  MyHomePage({Key? key, required this.title}) : super(key: key);
  final String title;

  static final _counter = 0.inj();

  static void _incrementCounter() {
    _counter.state++;
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: Text(title),
      ),
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: <Widget>[
            Text(
              'You have pushed the button this many times:',
            ),
            //Use of OnBuilder
            OnBuilder(
              listenTo: _counter,
              builder: () => Text(
                '${_counter.state}',
                style: Theme.of(context).textTheme.headline4,
              ),
            ),
          ],
        ),
      ),
      floatingActionButton: FloatingActionButton(
        onPressed: _incrementCounter,
        tooltip: 'Increment',
        child: Icon(Icons.add),
      ),
    );
  }
}
```
[See more details on OnBuilder api](on_builder_api)

## Child
Child widget is used in combination of other listener widgets to control the part of sub widget tree to rebuild.

```dart
Child(
  (child) => On(
      () => Colum(
          children: [
              Text('model.state'), // This part will rebuild
              child, //This part will not rebuild
          ],
      ),
  ).listenTo(model),
  child: WidgetNotToRebuild(),
);
```

## futureBuilder
```dart
Widget futureBuilder<F>({
    Future<F>? Function(T?, Future<T>)? future, 
    required Widget Function()? onWaiting, 
    required Widget Function(dynamic)? onError, 
    required Widget Function(F) onData, 
    void Function()? dispose, 
    SideEffects<F>? sideEffects, 
    Key? key
 }
)
```
`futureBuilder` listens to a future from the injected state and exposes callbacks to handle waiting, error, data state status.

It is important to notice that it listens to a future from the injected state and not to the injected state. Let's see the difference with this example:

```dart
final model = RM.injectFuture(()async=> ...);

//1- First widget
// listen using futureBuilder
//listen to the future of the state
model.futureBuilder(
    onWaiting: ()=> ..,
    onError: (error)=> ..
    onData: (data)=>...
)

//2- Second widget
//Listen using listenTo
//Listen to the state
OnBuilder.all(
    listenTo: model, 
    onWaiting: ()=> ..,
    onError: (err, refresh)=> ..
    onData: (data)=>...
)
```
Both ways of listening using `futureBuilder` (first widget) or `OnBuilder` (second widget) give the same result (Displaying a waiting widget the data or error widget).

The difference is when the state of the model is mutated the second widget will rebuild but the first widget (`futureBuilder`) will not rebuild.

For example, if we call the `refresh` method:
```dart
model.refresh();

//The first widget (futureBuilder) will not be affected

//But the second widget (listen) will display a waiting widget 
//then a data or error widget
```
In `futureBuilder`, onWaiting an `onError` are required but can be null. If any of the is set to null, the `onData` will be called instead.
```dart
model.futureBuilder(
    onWaiting: ()=> ..,
    onError: null// Here on error is null
    onData: (data)=>...
)
// when the future ends will error, the `onData` will be invoked
```
### future
The future parameter is optional. 
- If the future is not given and the state is injected using `RM.injectFuture`, that the future will be the injected future.
- If the future is not given and the state is not injected using `RM.injectFuture` it will throw an `ArgumentError`
### onWaiting
The callback is to be invoked if the future is waiting. If set to null, the `onData` will be called instead.
### onError
The callback is to be invoked if the future ends with an error. If set to null, the `onData` will be called instead.
### onData
The callback is to be invoked if the future ends with data.
### dispose
<<<<<<< HEAD
The callback to be involved when the widget is removed from the widget tree.
### sideEffects
Used for side effects. It takes an `SideEffects` object.
=======
The callback is to be involved when the widget is removed from the widget tree.
### onSetState
Used for side effects. It takes an `On` object.
>>>>>>> af94ca72fafa7fb51f17566a6142a5fc35a4bb9c

## streamBuilder
```dart
Widget streamBuilder<S>({
    required Stream<S>? Function(T?, StreamSubscription<dynamic>?) stream, 
    required Widget Function()? onWaiting, 
    required Widget Function(dynamic)? onError, 
    required Widget Function(S) onData, 
    Widget Function(S)? onDone, 
    void Function()? dispose, 
    SideEffects<S>? sideEffects, 
    Key? key
 }
)
```
