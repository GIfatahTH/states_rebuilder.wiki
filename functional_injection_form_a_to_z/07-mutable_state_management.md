

## The store

Let's use the mutable counter store.
```dart
//Global flag to control when a method should throw
bool shouldThrow = false;

class CounterStore {
  //methods can mutate the value of the counter field
  int counter;

  CounterStore(this.counter);

  //1- Synchronous mutation
  void incrementSync() {
    if (shouldThrow) {
      throw Exception('ERROR 😠');
    }
    counter++;
  }

  //2- Async mutation Future
  Future<void> futureIncrement() async {
    //Pessimistic 😢: wait until future completes without error to increment
    await Future.delayed(Duration(seconds: 1));
    if (shouldThrow) {
      throw Exception('ERROR 😠');
    }
    counter++;
  }

  //3- Async Stream
  Stream<void> streamIncrement() async* {
    //Optimistic 😄: start incrementing and if the future completes with error
    //go back the the initial state
    final oldState = counter;
    counter++;
    //As dealing with mutable state, yield here is used to notify listener
    //to rebuild to reflect the new state.
    yield null;

    await Future.delayed(Duration(seconds: 1));
    if (shouldThrow) {
      counter = oldState;
      yield null;
      throw Exception('ERROR 😠');
    }
  }
}
```

## Injection

```dart
final counter = RM.inject(() => CounterStore(0));
```

## The UI

```dart
class MyApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Directionality(
      textDirection: TextDirection.ltr,
      child: Column(
        children: [
          //rebuilder will rebuild only if counter has data
          counter.rebuilder(
            () {
              return Text('rebuilder: ${counter.state.counter}');
            },
          ),
          //whenRebuilder will rebuild each time the counter change its state,
          //and call the corresponding callback.
          counter.whenRebuilder(
            onIdle: () {
              return Text('whenRebuilder: Idle');
            },
            onWaiting: () {
              return Text('whenRebuilder: Waiting');
            },
            onError: (e) {
              return Text('whenRebuilder: ${e.message}');
            },
            onData: () {
              return Text('whenRebuilder: ${counter.state.counter}');
            },
          ),
        ],
      ),
    );
  }
}
```

## Test

```dart
void main() {
  setUp(() {
    shouldThrow = false;
  });
  testWidgets('Initial build', (tester) async {
    await tester.pumpWidget(MyApp());
    //Initial build
    expect(find.text('rebuilder: 0'), findsOneWidget);
    //
    expect(find.text('whenRebuilder: Idle'), findsOneWidget);

  });

  testWidgets('incrementSync without error', (tester) async {
    await tester.pumpWidget(MyApp());
    //Synchronously increment the counter
    counter.setState((s) => s.incrementSync());
    await tester.pump();

    expect(find.text('rebuilder: 1'), findsOneWidget);
    //onDate is invoked
    expect(find.text('whenRebuilder: 1'), findsOneWidget);

  });

  testWidgets('incrementSync with error', (tester) async {
    //set flag to throw
    shouldThrow = true;
    await tester.pumpWidget(MyApp());
    //Synchronously fail incrementing the counter 
    counter.setState((s) => s.incrementSync());
    await tester.pump();

    expect(find.text('rebuilder: 0'), findsOneWidget);

    //onError is invoked
    expect(find.text('whenRebuilder: ERROR 😠'), findsOneWidget);
  });

  testWidgets('futureIncrement without error', (tester) async {
    await tester.pumpWidget(MyApp());
    //await for one second and increment the counter
    counter.setState((s) => s.futureIncrement());
    await tester.pump();
    expect(find.text('rebuilder: 0'), findsOneWidget);

    //onWaiting is invoked
    expect(find.text('whenRebuilder: Waiting'), findsOneWidget);

    //After one second
    await tester.pump(Duration(seconds: 1));

    expect(find.text('rebuilder: 1'), findsOneWidget);
    //OnDate is called
    expect(find.text('whenRebuilder: 1'), findsOneWidget);
  });

  testWidgets('futureIncrement with error', (tester) async {
    shouldThrow = true;
    await tester.pumpWidget(MyApp());

    counter.setState((s) => s.futureIncrement());
    await tester.pump();

    expect(find.text('rebuilder: 0'), findsOneWidget);
    expect(find.text('whenRebuilder: Waiting'), findsOneWidget);

    //
    await tester.pump(Duration(seconds: 1));

    expect(find.text('rebuilder: 0'), findsOneWidget);

    expect(find.text('whenRebuilder: ERROR 😠'), findsOneWidget);
  });

  testWidgets('streamIncrement without error', (tester) async {
    await tester.pumpWidget(MyApp());
    //Increment counter from a stream
    counter.setState((s) => s.streamIncrement());
    await tester.pump();
    //the counter is increment
    expect(find.text('rebuilder: 1'), findsOneWidget);
    expect(find.text('whenRebuilder: 1'), findsOneWidget);

    //after one seconds
    await tester.pump(Duration(seconds: 1));
    //as the stream is done without error, no thing is changed
    expect(find.text('rebuilder: 1'), findsOneWidget);
    expect(find.text('whenRebuilder: 1'), findsOneWidget);
  });

  testWidgets('streamIncrement with error', (tester) async {
    shouldThrow = true;
    await tester.pumpWidget(MyApp());

    counter.setState((s) => s.streamIncrement());
    await tester.pump();
    //counter is incremented
    expect(find.text('rebuilder: 1'), findsOneWidget);
    expect(find.text('whenRebuilder: 1'), findsOneWidget);

    //
    await tester.pump(Duration(seconds: 1));
    //an error happened, the counter is decremented to the last value it has
    //and the stream emits the old value
    expect(find.text('rebuilder: 0'), findsOneWidget);
    //After that, the stream emits an error
    expect(find.text('whenRebuilder: ERROR 😠'), findsOneWidget);
  });
}
```

Note that `setState`,` rebuilder`, `whenRebuilder` are used sync, async future or async stream methods.

This means that you can use a sync method first, then refactor the method to return future or stream, without changing anything in the UI.


Here you find the full operational test ([link](https://github.com/GIfatahTH/states_rebuilder/tree/master/states_rebuilder_package/test/injected_a_to_z/07-mutable_state_management_test.dart))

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
