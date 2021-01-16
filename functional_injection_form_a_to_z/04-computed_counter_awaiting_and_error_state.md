# The state of a computed counter :


In this example we have two counters :

```dart
final counter1 = RM.inject(() => 0);
final counter2 = RM.inject(() => Counter());
```
where :
```dart
class Counter {
  int count;
  Future<void> increment() async {
    await Future.delayed(Duration(seconds: 1));
    if (Random().nextBool()) {
      throw Exception('Counter Error');
    }
    count++;
  }
}
```
We want a third counter which depends on `counter1` and `counter2` and has the sum of the two.

To do so, we use the `RM.injectComputed` :

```dart
final computedCounter = RM.injectComputed<int>(
  compute: (s) => counter1.state.count + counter2.state.count,
);
```

BUT, the increment method of `counter2` is async; that is:
* When `counter1` is incremented, `computedCounter` will be incremented (No problem).
* When `counter2` is incremented, it will await for its result.

We want `computedCounter`, to reflect the state of its dependents:
* If any of `counter1` or `counter2` is in the awaiting state, the `computedCounter` should be in the awaiting state.
* IF any of `counter1` or `counter2` is in the error state, the `computedCounter` is in the error state.

And that exactly what `RM.injectComputed` does. Let's check:

```dart
class CounterApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Directionality(
      textDirection: TextDirection.ltr,
      child: Column(
        children: [
         //listen to counter 1
          counter1.rebuilder(() {
            return Text('counter1: ${counter1.state.count}');
          }),
          //listen to counter2 using whenRebuilder
          counter2.whenRebuilder(
              onIdle: () => Text('counter2: Idle'),
              onWaiting: () => Text('counter2: Waiting...'),
              onError: (e) => Text('counter2: ${e.message}'),
              onData: () {
                return Text('counter2 :${counter2.state.count}');
              }),
         // listen to computedCounter using whenRebuilder
          computedCounter.whenRebuilderOr(
              onWaiting: () => Text('computedCounter: Waiting...'),
              onError: (e) => Text('computedCounter: ${e.message}'),
              builder: () {
                return Text('computedCounter: ${computedCounter.state}');
              }),
        ],
      ),
    );
  }
}
```

## Testing

First mock Counter class

```dart
class FakeCounter {
  final bool shouldThrow;
  Counter({this.shouldThrow = false});
  int count;
  Future<void> increment() async {
    await Future.delayed(Duration(seconds: 1));
    if (shouldThrow) {
      throw Exception('Counter Error');
    }
    count++;
  }
}
```

```dart
void main() {

  counter2.injectMock(() => FakeCounter());
  testWidgets('initial state ', (tester) async {
    await tester.pumpWidget(CounterApp());
    //
    //First build
    expect(find.text('counter1: 0'), findsOneWidget);
    //counter1 is in the idle state
    expect(find.text('counter2: Idle'), findsOneWidget);
    //computedCounter has the first compute
    expect(find.text('computedCounter: 0'), findsOneWidget);
  });

  testWidgets('increment one counter, change the computed counter',
      (tester) async {
    await tester.pumpWidget(CounterApp());
    //
    counter1.state++;
    await tester.pump();
    //counter1 incremented
    expect(find.text('counter1: 1'), findsOneWidget);
    expect(find.text('counter2: Idle'), findsOneWidget);
    //computedCounter incremented
    expect(find.text('computedCounter: 1'), findsOneWidget);


    //
    counter2.setState((s) => s.increment());
    await tester.pump();
    expect(find.text('counter1: 1'), findsOneWidget);
    // counter 2 is in the waiting state
    expect(find.text('counter2: Waiting...'), findsOneWidget);
    // because counter 2 is waiting, computedCounter is also waiting
    expect(find.text('computedCounter: Waiting...'), findsOneWidget);
  
    //After 1 seconds
    await tester.pump(Duration(seconds: 1));
    //counter1 is not changed
    expect(find.text('counter1: 1'), findsOneWidget);
    //counter2 has data and is incremented by one
    expect(find.text('counter2: 1'), findsOneWidget);
    //because both counter1 and counter2 are has data, computedCounter has data and displays the sum
    expect(find.text('computedCounter :2'), findsOneWidget);
  });

  testWidgets('counter2 throws error', (tester) async {
    //override mock to throw
    counter2.injectMock(() => Counter2(shouldThrow: true));

    await tester.pumpWidget(CounterApp());
    expect(find.text('rebuilder :0'), findsNWidgets(1));

    //
    counter1.state++;
    await tester.pump();
    //counter1 incremented
    expect(find.text('counter1: 1'), findsOneWidget);
    expect(find.text('counter2: Idle'), findsOneWidget);
    //computedCounter incremented
    expect(find.text('computedCounter: 1'), findsOneWidget);


    //
    counter2.setState((s) => s.increment());
    await tester.pump();
    expect(find.text('counter1: 1'), findsOneWidget);
    // counter 2 is in the waiting state
    expect(find.text('counter2: Waiting...'), findsOneWidget);
    // because counter 2 is waiting, computedCounter is also waiting
    expect(find.text('computedCounter: Waiting...'), findsOneWidget);
    //
    //After 1 seconds
    await tester.pump(Duration(seconds: 1));
    //counter1 is not changed
    expect(find.text('counter1: 1'), findsOneWidget);
    //counter2 hasError
    expect(find.text('counter2: Counter Error'), findsOneWidget);
    // because counter 2 has error, computedCounter is the has error state
    expect(find.text('computedCounter :Counter Error'), findsOneWidget);

  });
}
```

The bottom line: `RM.injectComputed` combines multiple injected models and listens to them to recalculate its state if any of the models it depends on changes, and have it reflect the global state so that:
* It is in the awaiting state if any of the injected models is int the awaiting state, and
* It is in the error state if any of the injected models is in the error state.

Here you find the full operational test ([link](https://github.com/GIfatahTH/states_rebuilder/tree/master/states_rebuilder_package/test/injected_a_to_z/04-async_computed_counter_app_test.dart))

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
