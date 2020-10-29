This is a count down timer example.

Let's start by defining the three states of our countdown timer:


```dart
enum TimerStatus { ready, running, paused }
```

We will use a stream to generate the ticks of the countdown timer.
```dart
final Injected<int> timer = RM.injectStream<int>(
  () => Stream.periodic(Duration(seconds: 1), (num) => num + 1),
  initialValue: 0,
  onInitialized: (_) {
    //We want to pause the subscription and set the timerState to the ready state
    //after first initializing the injected timer
    timer.subscription.pause();
    timerStatus.state = TimerStatus.ready;
  },
);
```


Now, injecting the `TimerStatus` enums
```dart
final timerStatus = RM.inject<TimerStatus>(
  () => TimerStatus.ready,

  //onData (each time timerStatus is changed)
  onData: (timerStatus) {
    switch (timerStatus) {
      //case timerStatus is running we resume the subscription
      case TimerStatus.running:
        timer.subscription.resume();
        break;
      //for other cases we pause the subscription
      case TimerStatus.ready:
      case TimerStatus.paused:
      default:
        if (!timer.subscription.isPaused) {
          //To avoid pausing more than once. (doc: If the subscription is paused more than once, an equal number of resumes must be performed to resume the stream.)
          timer.subscription.pause();
        }
        break;
    }
  },
);
```


We will use a calculated duration model to convert the ticks of the stream to a countdown timer.

```dart
// the initial timer value
final initialTimer = 60;


final duration = RM.injectComputed<int>(

  //Becaus the the invoked compute method is async we use computeAsync
  computeAsync: (_) async* {
    int d = initialTimer - timer.state;
    if (d < 1) {
      //at the end of the countdown reset and stop the timer
      await timer.refresh();
      //refresh is an async method, we have to await for it.
    }
    yield d;
  },
  //As we are using an async computation, we must defined the dependance explicitly
  asyncDependsOn: [timer],
  initialState: initialTimer,
);
```

In states_rebuilder, we need to distinguish between sync (returns void an object) and async computation (returns Future or Stream).

For the synchronous calculation, we use the `compute` parameter and the dependence of the other injected models is deduced automatically. While for asynchronous computation we have to use `computeAsync` and provide the dependency manually using the `asyncDependsOn` parameter.

The UI will look like this:

```dart
class TimerApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Directionality(
      textDirection: TextDirection.ltr,
      child: duration.rebuilder(
        () => Text('${duration.state}'),
      ),
    );
  }
}
```

Here are the events we could call:

```dart
void _pause() {
  timerStatus.state = TimerStatus.paused;
  //after setting the state to TimerStatus.paused, the onData of timerStatus is invoked and the stream is paused
}

void _resume() {
  timerStatus.state = TimerStatus.running;
  //after setting the state to TimerStatus.running, the onData of timerStatus is invoked and the stream is resumed

}


//reset and stop the countdown timer
void _reset() {
  //refreshing the state will close the current stream and restart new one, and call onInitialized callback which pauses the subscription.
  timer.refresh();
  //the stream is paused in the initial state
}

//reset and restart the timer from initial value
void _restart() {
  timer.refresh();
  //refreshing the state will close the current stream and restart new one, and call onInitialized callback which pauses the subscription.

  timerStatus.state = TimerStatus.running;
  //the stream will run again
}
```

## test

```dart
void main() {
  testWidgets('initial build', (tester) async {
    await tester.pumpWidget(TimerApp());
    //expect to see 60 displayed
    expect(find.text('60'), findsOneWidget);
    expect(timerStatus.state, TimerStatus.ready);
  });

  testWidgets('Start timer', (tester) async {
    await tester.pumpWidget(TimerApp());
    //start the countdown by calling _resume method
    _resume();
    await tester.pump();
    expect(timerStatus.state, TimerStatus.running);
    //timer is started 60 => 59 => 58 => 57
    await tester.pump(Duration(seconds: 1));
    expect(find.text('59'), findsOneWidget);

    await tester.pump(Duration(seconds: 1));
    expect(find.text('58'), findsOneWidget);

    await tester.pump(Duration(seconds: 1));
    expect(find.text('57'), findsOneWidget);
  });

  testWidgets('Pause timer', (tester) async {
    await tester.pumpWidget(TimerApp());
    _resume();

    await tester.pump(Duration(seconds: 3));
    expect(find.text('57'), findsOneWidget);

    //pausing the timer
    _pause();
    await tester.pump();
    expect(timerStatus.state, TimerStatus.paused);

    await tester.pump(Duration(seconds: 3));
    //after 3 seconds it still display 57
    expect(find.text('57'), findsOneWidget);
  });

  testWidgets('Pause and resume timer', (tester) async {
    await tester.pumpWidget(TimerApp());
    _resume();
    await tester.pump(Duration(seconds: 3));
    //
    _pause();
    await tester.pump();
    expect(timerStatus.state, TimerStatus.paused);
    expect(find.text('57'), findsOneWidget);

    //resuming the timer
    _resume();
    await tester.pump(Duration(seconds: 1));
    expect(find.text('56'), findsOneWidget);
    await tester.pump(Duration(seconds: 1));
    expect(find.text('55'), findsOneWidget);
    await tester.pump(Duration(seconds: 1));
    expect(find.text('54'), findsOneWidget);
  });

  testWidgets('Restart timer while running', (tester) async {
    await tester.pumpWidget(TimerApp());
    _resume();
    await tester.pump(Duration(seconds: 3));
    expect(find.text('57'), findsOneWidget);

    //stop the timer and reset to 60 and start the timer
    _restart();
    await tester.pump();
    expect(find.text('60'), findsOneWidget);
    await tester.pump(Duration(seconds: 1));
    expect(find.text('59'), findsOneWidget);
    await tester.pump(Duration(seconds: 1));
    expect(find.text('58'), findsOneWidget);
  });

  testWidgets('Reset timer while stopped', (tester) async {
    await tester.pumpWidget(TimerApp());
    _resume();
    await tester.pump(Duration(seconds: 3));
    expect(find.text('57'), findsOneWidget);
    _pause();
    await tester.pump();

    //pausing the timer and reset to 60 and stop
    _reset();
    await tester.pump();
    expect(find.text('60'), findsOneWidget);
    await tester.pump(Duration(seconds: 1));
    expect(find.text('60'), findsOneWidget);
    await tester.pump(Duration(seconds: 1));
    expect(find.text('60'), findsOneWidget);
  });

  testWidgets('Auto reset timer after done', (tester) async {
    await tester.pumpWidget(TimerApp());
    _resume();
    await tester.pump();
    expect(find.text('60'), findsOneWidget);
    await tester.pump(Duration(seconds: 1));
    expect(find.text('59'), findsOneWidget);
    await tester.pump(Duration(seconds: 1));
    expect(find.text('58'), findsOneWidget);
    // after 60 second the timer is reset to initial value and stops
    await tester.pump(Duration(seconds: 56));
    expect(find.text('2'), findsOneWidget);
    await tester.pump(Duration(seconds: 1));
    expect(find.text('1'), findsOneWidget);
    await tester.pump(Duration(seconds: 1));
    expect(find.text('60'), findsOneWidget);
    await tester.pump(Duration(seconds: 1));
    expect(find.text('60'), findsOneWidget);
  });
}
```



Here you find the full operational test ([link](https://github.com/GIfatahTH/states_rebuilder/tree/master/states_rebuilder_package/test/injected_a_to_z/13-count_down_timer_test.dart))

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
