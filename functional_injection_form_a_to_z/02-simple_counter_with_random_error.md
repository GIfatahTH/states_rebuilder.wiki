# Simple counter with random error using functional dependency injection:

Let use this `Counter` model:
```dart
class Counter {
  final int _incrementBy;
  Counter({int incrementBy = 1}) : _incrementBy = incrementBy;
  //
  int _count = 0;
  int get count => _count * _incrementBy;
  void increment() {
    //
    if (Random().nextBool()) {
      throw Exception('Counter Error');
    }
    _count++;
  }
}
```
Notice that increment method will throw randomly. The app can not be tested unless this counter is mocked.

Now its time of functional injection : 

```dart
final counter = RM.inject<int>(
  () => Counter(),
  onData: (counter) => print('counter = $counter'),
  onError: (e, s) => print('error: $e'),
);
```

The `onDate` and `onError` define a global side effects to be executed, when the counter emits a nonfiction with data and error respectively.

The UI looks like this:
```dart
class CounterApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Directionality(
      textDirection: TextDirection.ltr,
      child: counter.rebuilder(
        () => Text('${counter.state.count}'),
      ),
    );
  }
}
```

## Testing
To test the app, we have to fake the Counter implementation and control when the increment method throws:

```dart
class FakeCounter extends Counter {
  final int _incrementBy;
  //Use defined parameter to control when the increment throws
  final bool shouldThrow;
  FakeCounter({int incrementBy = 1, this.shouldThrow = false})
      : _incrementBy = incrementBy;
  int _count = 0;
  @override
  int get count => _count * _incrementBy;

  @override
  void increment() {
    //when shouldThrow is true the counter throws
    if (shouldThrow) {
      throw Exception('Counter Error');
    }
    _count++;
  }
}
```

```dart

void main() {
  //Default injected mock
  //increment by 2 without error
  counter.injectMock(() => FakeCounter(incrementBy: 2));
  //
  testWidgets('should increment counter', (tester) async {
    await tester.pumpWidget(CounterApp());
    //Initial value
    expect(find.text('0'), findsOneWidget);
    //Increment using setState:
    counter.setState((s) => s.increment());
    await tester.pump();
    //expect is incremented by 2
    expect(find.text('2'), findsOneWidget);
    //anOther increment
    counter.setState((s) => s.increment());
    await tester.pump();
    //expect is incremented by 2
    expect(find.text('4'), findsOneWidget);
  });
  //


  testWidgets('should throw error (override injection to throw error)',
      (tester) async {
    //override the injection (increment by 10 with error)
    counter.injectMock(() => FakeCounter(incrementBy: 10, shouldThrow: true));
    await tester.pumpWidget(CounterApp());
    //Initial build
    expect(find.text('0'), findsOneWidget);
    //increment the counter
    counter.setState((s) => s.increment());
    await tester.pump();
    //expect the counter has error
    expect(counter.hasError, isTrue);
    expect(counter.error.message, 'Counter Error');
    //
    //the onError side effect defined when injecting counter is executed.
  });

  testWidgets('setState error override error defined in the injection',
      (tester) async {
    counter.injectMock(() => FakeCounter(incrementBy: 10, shouldThrow: true));
    String _errorMessage;
    //
    await tester.pumpWidget(CounterApp());
    //initial build
    expect(find.text('0'), findsOneWidget);
    //increment counter
    counter.setState(
      (s) => s.increment(),
      //This enError will be used instead of the onError defined while injection counter
      onError: (_, error) => _errorMessage = error.message,
    );
    await tester.pump();
    //verify the onError of setState is executed
    expect(_errorMessage, 'Counter Error');
    expect(errorFromInjection, null);
    //
  });
  testWidgets('should use the default injected mock (when run all tests)',
      (tester) async {
    //this will use the default fake implementation (increment by 2 without error)
    await tester.pumpWidget(CounterApp());
    expect(find.text('0'), findsOneWidget);
    counter.setState((s) => s.increment());
    await tester.pump();
    expect(find.text('2'), findsOneWidget);
    counter.setState((s) => s.increment());
    await tester.pump();
    expect(find.text('4'), findsOneWidget);
  });
}
```

Here you find the full operational test ([link](https://github.com/GIfatahTH/states_rebuilder/tree/master/states_rebuilder_package/test/injected_a_to_z/02-counter_with_error_test.dart))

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