With states_rebuilder, you can persist some of the app’s state to localStorage and restore it when the application is restarted.

To set states_rebuilder to store state, follow these steps:

## implement `IPersistStore`
`IPersistStore` is an abstract class to implement and override five methods with a localStorage service of your choice (SharedPreferences, Hive, ...),

> states_rebuilder does not have a localStorage provider by default. It is simply because
* Depending on third party library increase in maintenance cost.
* Almost all non-trivial applications must store data locally and use one of the localStorage plugins.
* Writing a few lines of code for the whole application is not a heavy task.

I will use `sharedPreferences` for the demo:

```dart
class SharedPreferencesImp implements IPersistStore {
  SharedPreferences _sharedPreferences;
  
  @override
  Future<void> init() async {
    _sharedPreferences = await SharedPreferences.getInstance();
  }

  @override
  T read<T>(String key) {
    return _sharedPreferences.getString(key) as T;
  }

  @override
  Future<void> write<T>(String key, T value) {
    return _sharedPreferences.setString(key, value as String);
    //You can throw custom exceptions here.
  }

  @override
  Future<void> delete(String key) async {
    return _sharedPreferences.remove(key);
  }

  @override
  Future<void> deleteAll() {
    return _sharedPreferences.clear();
  }
}
```

This is the hard part.

## Injection

```dart
final counter = RM.inject<int>(
  () => 0,
  persist:()=> PersistState(
    key: 'counter1',
    toJson: (state) => '$state',
    fromJson: (json) => int.parse(json),
  ),
  onError: (err, stack){
    //If the persistance fails, the error is captured here, and the state is undone to the
    //last valid state
  }
);
```
The `persist` parameter takes an instance of `PersistState` :
- `key`: is a String identifier of the state to be used in the `localStorage`.
- `toJson`: callbacks that expose the current state and return a `String` representation of the state.
- `fromJson`: Callback that exposes a `String` representation of the state and returns the parsed state.

> Persistance is done optimistically, that is the state is mutated and the persistance is performed in the background. If the persistance fails, the state is undone the the old state before persistance, and onError hook is invoked.

> We will see later with more complex objects.

## the UI:

```dart
void main() async {

  //Pass the persistance provider you created to  states_rebuilder and wait for it to initialize.
  await RM.localStorageInitializer(SharedPreferencesImp());
  runApp(MyApp());
}
```
That all you need to do! Now states_rebuilder takes the state object and saves it to persisted storage whenever it changes. Then on app launch, it retrieves this persisted state and uses it.

Likewise, you can use `RM.injectFuture` to persist the state of a Future. When restarting the app, the future will not be triggered unless you trigger it manually using the `Injected.refresh` method.

>The persistance provider implementation defined in the main method is the default implementation used by any `PersistState`. In some cases we may want to use another persistance provider for a particular state. To do so use the `PersistState.persistStateProvider` parameter: 
  ```dart
  final counter = RM.inject<int>(
    () => 0,
    persist:()=> PersistState(
      key: 'counter1',
      toJson: (state) => '$state',
      fromJson: (json) => int.parse(json),
      //For this state the default persistance provider is overridden.
      persistStateProvider: MyAnOtherPersistanceProvider()
    ),
  );


## PersistOn:
The default behavior is to store the state whenever it changes. In some situations, this may not be the optimal choice.

states_rebuilder gives you two other choices:

* Persist the state one time when the state is disposed.
```dart
final counter = RM.inject<int>(
  () => 0,
  persist:()=> PersistState(
    key: 'counter1',
    toJson: (state) => '$state',
    fromJson: (json) => int.parse(json),
    //Add this line
    persistOn: PersistOn.disposed,
  ),
);
```
* Persist the state manually.

```dart
final counter = RM.inject<int>(
  () => 0,
  persist:()=> PersistState(
    key: 'counter1',
    toJson: (state) => '$state',
    fromJson: (json) => int.parse(json),
    //Add this line
    persistOn: PersistOn.manualPersist,
  ),
);
```
To persist the state use: 
```dart
counter.persistState()
```
## Throttling persistence:
To avoid overloading the localStorage provider when the state changes frequently, you can set a throttling delay:

```dart
final counter = RM.inject<int>(
  () => 0,
  persist:()=> PersistState(
    key: 'counter1',
    toJson: (state) => '$state',
    fromJson: (json) => int.parse(json),
    //Add this line
    throttleDelay: 3000,//in a 3 seconds' window, one state is persisted (the last one).
  ),
);
```

In all case you can delete the persisted state using:
```dart
counter.deletePersistState()
```
or delete all :
```dart
counter.deleteAll()
```

to refresh the state to its initial value:
```dart
counter.refresh()
```


## More complex object:

No matter how complex the object is, the only requirement is that it must have `toJson` and `fromJson` methods:

For example, I used vsCode to generate this data class. You can use a serializable library for example:

```dart
class Counter {
  int count;
  Counter({
    this.count,
  });

  void increment() => count++;

  Map<String, dynamic> toMap() {
    return {
      'count': count,
    };
  }

  factory Counter.fromMap(Map<String, dynamic> map) {
    if (map == null) return null;

    return Counter(
      count: map['count'],
    );
  }

  String toJson() => json.encode(toMap());

  factory Counter.fromJson(String source) =>
      Counter.fromMap(json.decode(source));
}
```
to inject:

```dart
final counter = RM.inject<Counter>(
  () => Counter(0),
  persist:()=> PersistState(
    key: 'counter1',
    toJson: (s) => s.toJson(),
    fromJson: (json) => Counter.fromJson(json),
  ),
);
```

## testing:

states_rebuilder, has a prebuilt mock that you can use in your test:

```dart
void main() async {
 await RM.localStorageInitializerMock();
}
```

## Examples

### Injection
```dart
final counterFuture = RM.injectFuture(
  () => Future.delayed(Duration(seconds: 1), () => 0),
  //Once the persist parameter is defined the state is persisted
  persist:()=> PersistState(
    key: 'counterFuture',
    fromJson: (json) => int.parse(json),
    toJson: (s) => '$s',
  ),
);

//We use var here to set counter for another options in test
var counter = RM.inject(
  () => 0,
  persist:()=> PersistState(
    key: 'counter',
    fromJson: (json) => int.parse(json),
    toJson: (s) => '$s',
  ),
);

//Used to dispose counter for test
final switcher = RM.inject(() => true);
```

### UI 
```dart
class App extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Directionality(
      textDirection: TextDirection.ltr,
      child: Column(
        children: [
          switcher.rebuilder(
            () => switcher.state
                ? counter.rebuilder(
                    () => Text('counter: ${counter.state}'),
                  )
                : Container(),
          ),
          counterFuture.whenRebuilderOr(
            onWaiting: () => Text('Waiting...'),
            builder: () => Text('counterFuture: ${counterFuture.state}'),
          ),
        ],
      ),
    );
  }
}
```

### Test 
```dart
void main() async {
  //Inject a mocked implementation of ILocalStorage
  //it return a store of type Mao
  final store = await RM.localStorageInitializerMock();
  setUp(() {
    store.clear();
  });
  testWidgets('persist state onData (Default) no initial persisted state',
      (tester) async {
    await tester.pumpWidget(App());
    //verify store is empty
    expect(store.isEmpty, isTrue);
    expect(store['counter'], null);
    expect(store['counterFuture'], null);
    //verify that counterFuture is waiting
    expect(find.text('Waiting...'), findsOneWidget);
    //
    //After on second
    await tester.pump(Duration(seconds: 1));
    //counterFuture has data '0'
    expect(find.text('counterFuture: 0'), findsOneWidget);
    //verify the the  obtained value is persisted
    expect(store['counter'], null);
    expect(store['counterFuture'], '0');

    //change the state of counter
    counter.state++; //0+1=1
    await tester.pump();
    //verify  the new state is persisted
    expect(store['counter'], '1');
    expect(store['counterFuture'], '0');

    //change the state of counterFuture
    counterFuture.state++;
    await tester.pump();
    expect(store['counter'], '1');
    expect(store['counterFuture'], '1');
  });

  testWidgets('persist state onData (Default) with initial persisted state',
      (tester) async {
    //Fil the store with what would be persisted store form older session
    store.addAll({
      'counter': '10',
      'counterFuture': '10',
    });

    await tester.pumpWidget(App());

    //The state is retreaded from the store,
    //The future does not started
    expect(find.text('counter: 10'), findsOneWidget);
    expect(find.text('counterFuture: 10'), findsOneWidget);
  });

  testWidgets('refresh state should reset the persistent state',
      (tester) async {
    store.addAll({
      'counter': '10',
      'counterFuture': '10',
    });

    await tester.pumpWidget(App());

    //
    expect(find.text('counter: 10'), findsOneWidget);
    expect(find.text('counterFuture: 10'), findsOneWidget);

    //Refresh the counter state
    counter.refresh();
    await tester.pump();
    //Back to 0
    expect(find.text('counter: 0'), findsOneWidget);
    expect(store['counter'], '0');
    //
    //Refresh counterFuture
    counterFuture.refresh();
    await tester.pump();
    //The counterFuture store still hold 10
    expect(store['counterFuture'], '10');
    //It is waiting for the future
    expect(find.text('Waiting...'), findsOneWidget);
    //
    //After one second
    await tester.pump(Duration(seconds: 1));
    //the counterFuture store is reset
    expect(store['counterFuture'], '0');
    expect(find.text('counterFuture: 0'), findsOneWidget);
  });

  testWidgets('persist state onDisposed ', (tester) async {
    counter = RM.inject(
      () => 0,
      persist:()=> PersistState(
        key: 'counter',
        fromJson: (json) => int.parse(json),
        toJson: (s) => '$s',
        persistOn: PersistOn.disposed,
      ),
    );

    await tester.pumpWidget(App());
    expect(store.isEmpty, isTrue);
    expect(store['counter'], null);
    expect(store['counterFuture'], null);
    //
    await tester.pump(Duration(seconds: 1));
    expect(store['counter'], null);
    expect(store['counterFuture'], '0');

    //increment counter
    counter.state++;
    await tester.pump();
    //the new state is not persisted
    expect(store['counter'], null);
    expect(store['counterFuture'], '0');
    //
    //Dispose the state
    switcher.state = !switcher.state;
    // Or calling counter.dispose() manually
    await tester.pump();
    //the counter state is persist after it is disposed
    expect(store['counter'], '1');
    expect(store['counterFuture'], '0');
  });

  testWidgets('persist and delete state manually ', (tester) async {
    counter = RM.inject(
      () => 0,
      persist:()=> PersistState(
        key: 'counter',
        fromJson: (json) => int.parse(json),
        toJson: (s) => '$s',
        persistOn: PersistOn.disposed,
      ),
    );

    await tester.pumpWidget(App());
    expect(store.isEmpty, isTrue);
    expect(store['counter'], null);
    expect(store['counterFuture'], null);
    //
    await tester.pump(Duration(seconds: 1));
    expect(store['counter'], null);
    expect(store['counterFuture'], '0');

    //
    counter.state++;
    await tester.pump();
    expect(store['counter'], null);
    expect(store['counterFuture'], '0');
    //manually persist the state
    counter.persistState();
    await tester.pump();
    expect(store['counter'], '1');
    expect(store['counterFuture'], '0');
    //delete the persisted state
    counter.deletePersistState();
    await tester.pump();
    expect(store['counter'], null);
    expect(store['counterFuture'], '0');
  });

  testWidgets('throttle the persistance', (tester) async {
    counter = RM.inject(
      () => 0,
      persist:()=> PersistState(
        key: 'counter',
        fromJson: (json) => int.parse(json),
        toJson: (s) => '$s',
        throttleDelay: 3000,
      ),
    );
    await tester.pumpWidget(App());
    expect(store['counter'], null);
    expect(find.text('counter: 0'), findsOneWidget);

    //first increment
    counter.state++;
    //after the first second
    await tester.pump(Duration(seconds: 1));
    //the state is not persisted
    expect(store['counter'], null);
    //the state is mutated and displayed
    expect(find.text('counter: 1'), findsOneWidget);
    //
    //second increment
    counter.state++;
    //after the another second
    await tester.pump(Duration(seconds: 1));
    //the state is not persisted
    expect(store['counter'], null); 
    //the state is mutated and displayed
    expect(find.text('counter: 2'), findsOneWidget);
    //
    counter.state++;
    await tester.pump(Duration(seconds: 1));
    //After three seconds as in the throttleDelay the state is persisted
    expect(store['counter'], '3');
    expect(find.text('counter: 3'), findsOneWidget);
  });
}
```

Here you find the full operational test ([link](https://github.com/GIfatahTH/states_rebuilder/tree/master/states_rebuilder_package/test/injected_a_to_z/17-persiting_the_state_test.dart))


## Tutorial contents :

1. [Simple counter app](01-simple_counter)
2. [Simple counter app with random error](02-simple_counter_with_random_error)
3. [Computed counter](03-computed_counter)
4. [The `isWaiting` and `hasError` state of a computed counter](04-computed_counter_awaiting_and_error_state)
5. [Authentication and fetching products example](05-authentication_and_fetch_products)
6. [User auto log in example](06-user_auto_log_in)
7. [Merging/combining many injected models](05-merging_injected_models)
8. [Mutable state management](07-mutable_state_management)
9. [Immutable state management](08-immutable_state_management)
10. [Flavors and Development environments](09_flavor)
11. [Undo / redo a state](10-undo_redo_state)
12. [Side effects without BuildContext](11-side_effects_without_buildContext)
13. [Timer example](12.timer)
14. [countdown timer example](13-count_down_timer)
15. [Search app](14-search_app)
16. [Localizations example](15-localizations)
17. [Localizations with plurals example](16-localizations_with_plurals)
18. [Persist the state in a localStorage](17-persisting_the_state)
19. [Inherited inject (Widget-wise injection)](17-inherited_inject)
20. [states_rebuilder as Provider](17-states_rebuilder_as_provider)
21. [Exceptions](17-exceptions)
22. [Debugging](18-debug_printing)
23. [Performance](19-performance)