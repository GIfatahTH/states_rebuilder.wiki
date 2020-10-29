# Simple counter with functional dependency injection:

## Injection
First, create a global counter variable and inject a "0".
```dart
 final Injected<int> counter = RM.inject<int>(() => 0,
 );
```
> `RM.inject` is used to inject primitives, enumerations, and plain dart objects.
> To inject Futures, Streams, flavors or  computed objects, we use respectively `RM.injectFuture`,` RM.injectStream`, `RM.injectFlavor` and` RM.injectComputed`. (In this series, we will go through all of these types of injection).

The global counter variable holds a reference to the state which is not global. It is easily consumed, mocked, and tested.


Let's see how to use the counter state and how to mutate it and notify its observers:

## Consuming and Subscription
```dart
class CounterApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Directionality(
      textDirection: TextDirection.ltr,
      //
      child: counter.rebuilder(
        () => Text('${counter.state}'),
      ),
    );
  }
}
```

* To get the current state of the counter, we use the `state` getter:
    ```dart
    final int counterState = counter.state;
    ```
* To subscribe to the counter, we use the `rebuilder` of Injected counter:
    ```dart
    counter.rebuilder(
        () => Text('${counter.state}'),
    )

    //This is exactly equivalent to :
    StateBuilder(
        observe: ()=> counter.getRM,
        builder: (context, counterRM) => Text('${counter.state}'),
    )
    ```

Use the `StateBuilder` widget if you want more options it offers, otherwise` rebuilder` does the job.

> There are four other ways to subscribe to an Injected model: `whenRebuilder`,` whenRebuilderOr`, `futureBuilder` and` streamBuilder`.

The particularity of the `rebuilder` method is that it will only rebuild if the injected model emits a notification with the status` hasData` is true.

## Testing
```dart
void main() {

  testWidgets('First test : should increment counter', (tester) async {
    await tester.pumpWidget(CounterApp());
    // Initial value
    expect(find.text('0'), findsOneWidget);
    //Increment and notify observers
    counter.state++;
    //Typically called inside onPressed callback of a button
    // RaisedButton(
    //    onPressed: ()=> counter.state++,
    //    child: ...
    //)
    //
    await tester.pump();
    //the counter is incremented and the widget is refreshed to display it.
    expect(find.text('1'), findsOneWidget);
  });

  //Even if you run all tests, the two tests are independent
  //This shows that the even counter is global, its state is not.
  testWidgets('Second test: should increment counter', (tester) async {
    await tester.pumpWidget(CounterApp());
    //
    //If the state is global, it will fail while running all tests
    expect(find.text('0'), findsOneWidget);
    //
    counter.state++;
    await tester.pump();
    expect(find.text('1'), findsOneWidget);
  });
}
```

## Mocking the implementation

We can easily mock the implementation of the Injected counter and override the original one.

```dart
void main() {
  //Inject a mock implementation of counter.
  //This is the default mock implementation. It can be overridden for any particular test.
  counter.injectMock(() => 1); //We changed the initial value from zero to one
  //for each type of injection there is a corresponding type of mock injection (See next tutorials)

  testWidgets('should increment counter with initial value of 1', (tester) async {
    await tester.pumpWidget(CounterApp());
    //
    expect(find.text('1'), findsOneWidget);//Notice 1 not 0
    //
    counter.state++;
    await tester.pump();
    expect(find.text('2'), findsOneWidget);
  });

  testWidgets('Override the mock injection For this test', (tester) async {
    //override the mock injection
    //This will be available only inside this test.
    counter.injectMock(() => 100); //We changed the initial value from 0 to 100

    await tester.pumpWidget(CounterApp());
    //
    //Note '100 'which comes from the overridden mock injection
    expect(find.text('100'), findsOneWidget); //notice 100 not 0 nor 1
    //
    counter.state++;
    await tester.pump();
    expect(find.text('101'), findsOneWidget);

    //the next test the default counter mock will be used
  });

  testWidgets('should use the default mock', (tester) async {
    await tester.pumpWidget(CounterApp());
    //
    //Note '1' which comes from the default mock
    expect(find.text('1'), findsOneWidget); //notice back to 1
    //
    counter.state++;
    await tester.pump();
    expect(find.text('2'), findsOneWidget);
  });
}
```
Tests will pass whether run one by one or all.

## The API

```dart
final Injected<int> counter = RM.inject<int>(
  () => 0,
  // -- Optionally

  // For side effects. Defined here globally and can be overridden using setState
  onData: (int state) => print('data $state'),
  onWaiting: () => print('waiting'),
  onError: (e, s) => print('error : $e'),


  //Executed after the state is first Initialized
  onInitialized: (int state) => print('Initialized'),


  //For disposing resources
  //It will be called when the last observer is removed from the widget tree
  //ie: when no observer is observing it.
  onDisposed: (int state) => print('disposed'),

  //To manually dispose the model, set autoDisposeWhenNotUsed, and 
  //call the dispose() method.
  autoDisposeWhenNotUsed: true // default to true

  //If not null an informative message about the state is printed in the console.
  //
  //The provided String will be added at the beginning of the message.
  debugPrintWhenNotifiedPreMessage: 'computedCounter',

);
```

### methods
The Injected model has all the ReactiveModel methods
```dart

//mutate the state of counter
counter.setState(()=>..,
onData : ... //override the onDate defined globally for this particular call
);

//reset and reinject the counter
counter.refresh();

//notify observers
counter.notify();

//dispose and clean the counter state
counter.dispose();


//go back to the last valid state of counter
counter.undoState();

//redo the undo
counter.redoState();

```

Note that injected models are automatically disposed when they are no longer in use. If this is not the desired behavior, you can manually dispose the injected models by:
* set `autoDisposeWhenNotUsed` to false,
* use the `dispose()` method of an injected model to dispose and clean it.
* You can use the static `RM.disposeAll()` method to remove and clean up all injected models.


Here you find the full operational test ([link](https://github.com/GIfatahTH/states_rebuilder/tree/master/states_rebuilder_package/test/injected_a_to_z/01-simple_counter_app_test.dart))

To see more complete apps, link to: 
* [**User posts and comments (Using global functional injection)**](https://github.com/GIfatahTH/states_rebuilder/tree/master/examples/007-2-clean_architecture_dane_mackier_app_with_functional_injection)
* [**Todo MVC with immutable state and firebase cloud service (Using global functional injection)**](https://github.com/GIfatahTH/states_rebuilder/tree/master/examples/009-1-2-clean_architecture_todo_mvc_cloud_firestore_immutable_state_with_functional_injection)
* [**Todo MVC with mutable state and sharedPreferences for persistence (Using global functional injection)**](https://github.com/GIfatahTH/states_rebuilder/tree/master/examples/009-2-2-clean_architecture_todo_mvc_mutable_state-with__functional_injection)
* [**Todo MVC following flutter_bloc library approach (Using global functional injection)**](https://github.com/GIfatahTH/states_rebuilder/tree/master/examples/09-3-2-todo_mvc_the_flutter_bloc_way_with__functional_injection)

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
