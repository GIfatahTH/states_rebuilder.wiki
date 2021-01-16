# computed counter with random error using functional dependency injection:

We have two injected simple counters :

```dart
final counter1 = RM.inject(() => 10);
final counter2 = RM.inject(() => 10);
```

We want the third counter to be calculated from both counters by:
* Addition of counter1 and counter2;
* Convert the result to a string and take the first character.
* We want the state of the third counter to be updated if any of the counters change.

For this, we use `RM.injectComputed`: 
```dart
final computedCounter = RM.injectComputed<String>(
  compute: (String oldState) {
    return '${counter1.state + counter2.state}'[0];
  },
);
```

Note that we can just use RM.inject, like this:

```dart
final computedCounter = RM.inject<String>(
  () {
    return '${counter1.state + counter2.state}'[0];
  },
);
```
BUT the difference is that when using `RM.injectComputed`, the `computedCounter` will listen to the injected models it depends on, where `RM.inject` does not.


Another advantage of using `RM.injectComputed` is that the result is cached and evaluated only if one of its dependent models changes.

That is, if `counter1` and/or `counter2` changes, but the final result of the calculation is not changed, the `computedCounter`  will not notify its observers.

To test the behavior of `computedCounter` let's define three global variables to track the number of rebuilds:

```dart
int numberOfCounter1Rebuild = 0;
int numberOfCounter2Rebuild = 0;
int numberOfComputedRebuild = 0;

class CounterApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Directionality(
      textDirection: TextDirection.ltr,
      child: Column(
        children: [
          counter1.rebuilder(() {
            numberOfCounter1Rebuild++;
            return Text('counter1 : ${counter1.state}');
          }),
          counter2.rebuilder(() {
            numberOfCounter2Rebuild++;
            return Text('counter2 : ${counter2.state}');
          }),
          computedCounter.rebuilder(() {
            numberOfComputedRebuild++;
            return Text('computedCounter : ${computedCounter.state}');
          }),
        ],
      ),
    );
  }
}
```

```dart
void main() {
  //We must reset the values of global variable before each test
  setUp(() {
    numberOfCounter1Rebuild = 0;
    numberOfCounter2Rebuild = 0;
    numberOfComputedRebuild = 0;
  });


  testWidgets('initial build', (tester) async {
    await tester.pumpWidget(CounterApp());
    //expect counter1 = 10
    expect(find.text('counter1 : 10'), findsOneWidget);
    //expect counter2 = 10
    expect(find.text('counter2 : 10'), findsOneWidget);
    //expect computedCounter = '2' ( 10 + 10 = 20 (taking the first character))
    expect(find.text('computedCounter : 2'), findsOneWidget);

    //all build trackers are incremented by one (the first build)
    expect(numberOfCounter1Rebuild, 1);
    expect(numberOfCounter2Rebuild, 1);
    expect(numberOfComputedRebuild, 1);
  });

  testWidgets('increment counter1 => computedCounter is incremented',
      (tester) async {
    await tester.pumpWidget(CounterApp());
    await tester.pump();

    counter1.state = counter1.state + 10;
    await tester.pump();

    expect(find.text('counter1 : 20'), findsOneWidget);//changed
    expect(find.text('counter2 : 10'), findsOneWidget);//not changed
    expect(find.text('computedCounter : 3'), findsOneWidget);//changed


    //counter 1 is rebuilt
    expect(numberOfCounter1Rebuild, 2);
    //counter 2 is not rebuilt
    expect(numberOfCounter2Rebuild, 1);
    //computedCounter is rebuilt
    expect(numberOfComputedRebuild, 2);
  });

  testWidgets('increment counter2 => computedCounter is incremented',
      (tester) async {
    await tester.pumpWidget(CounterApp());
    counter2.state = counter2.state + 10;
    await tester.pump();

    expect(find.text('counter1 : 10'), findsOneWidget);//not changed
    expect(find.text('counter2 : 20'), findsOneWidget);//changed
    expect(find.text('computedCounter : 3'), findsOneWidget);//changed

    //
    //counter 1 is not rebuilt
    expect(numberOfCounter1Rebuild, 1);
    //counter 2 is  rebuilt
    expect(numberOfCounter2Rebuild, 2);
    //computedCounter is rebuilt
    expect(numberOfComputedRebuild, 2);
  });

  testWidgets(
      'computedCounter will not rebuild if the competed result is not changed',
      (tester) async {
    await tester.pumpWidget(CounterApp());

    // initial rebuild
    expect(find.text('counter1 : 10'), findsOneWidget);
    expect(find.text('counter2 : 10'), findsOneWidget);
    expect(find.text('computedCounter : 2'), findsOneWidget);

    counter1.state++;

    await tester.pump();

    expect(find.text('counter1 : 11'), findsOneWidget);
    expect(find.text('counter2 : 10'), findsOneWidget);
    // 11 + 10 = 21, the computed first digit is 2.
    expect(find.text('computedCounter : 2'), findsOneWidget);

    //counter 1 is rebuilt
    expect(numberOfCounter1Rebuild, 2);
    //counter 2 is  rebuilt
    //The computedCounter is not rebuilt,
    //because the its value does not change
    expect(numberOfComputedRebuild, 1);
  });
}
```

## RM.injectComputed API

```dart
final computedCounter = RM.injectComputed<T>(
  // For sync computation.
  //returns T
  compute: (T oldState)=> ...,

  //For async computation
  //returns Stream<T>
  computeAsync: (T oldState)=> ...
  //For async computation we must explicitly declare dependency
  dependsOnAsync: [...] // List of Injected model it depends on.
  //
  //initial value
  initialState: '0',

  //when to re-execute the compute callback
  shouldCompute: (String state) => true,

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
);
```

* `compute` and` computeAsync` are exclusive, only one of them must be defined.
* `compute` is used for the sync calculation. In this case, the dependent models are automatically recognized.
* `computeAsync` is used for asynchronous computation. In this case, the dependent models must be explicitly declared using the `dependOnAsync` parameter.
* For more complex calculations, we can control when to reevaluate the `compute` callback using `shouldCompute`.

See the following tutorials in this series for more examples of using `RM.injectComputed`.

Here you find the full operational test ([link](https://github.com/GIfatahTH/states_rebuilder/tree/master/states_rebuilder_package/test/injected_a_to_z/03-computed_counter_test.dart))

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
