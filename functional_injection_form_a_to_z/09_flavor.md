
To work with two environment, we first define an interface :

```dart
abstract class IConfiguration {
  String appName;
  Color primaryColor;
  //
  //more ...
}
```

And these are the dev and prod implementations of the interface :
```dart
//Development implementation
class DevConfiguration implements IConfiguration {
  @override
  String appName = 'Development configuration';

  @override
  Color primaryColor = Colors.red;
}

//Production implementation
class ProdConfiguration implements IConfiguration {
  @override
  String appName = 'Production configuration';

  @override
  Color primaryColor = Colors.blue;
}
```
It is more convenient to use an enumeration to distinguish our dev and prod environment :
```dart
enum env { DEV, PROD }
```

## Injection
```dart
//USe injectInterface to register the two implementation
final configuration = RM.injectFlavor({
  env.DEV: () => DevConfiguration(),
  env.PROD: () => ProdConfiguration(),
});
```

## UI

```dart
class _MyAppState extends State<MyApp> {
  @override
  void dispose() {
   //As the injected configuration model is not listened to, It is not automatically disposed.
   //For this reason, we have to dispose and clean it manually, ether by calling the 
   //method `dispose()` of the injectComputedMock model:
    configuration.dispose();

    //OR by using the static method RM.disposeAll to dispose and clean all models
    //RM.disposeAll();

    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return Directionality(
      textDirection: TextDirection.ltr,
      child: Text(configuration.state.appName),
    );
  }
}
```

Disposing a model means: 
* Unregistering it from the the injected model.
* Canceling any  pending future it will be cancel.
* Closing any open stream.
* calling the user defined onDisposed callback


## Test:

```dart
void main() {

  testWidgets('Development Configuration', (tester) async {
    //Choose the active environment
    Injector.env = env.DEV;
    await tester.pumpWidget(MyApp());

    expect(find.text('Development configuration'), findsOneWidget);
    expect(configuration.state.primaryColor, Colors.red);
  });

  testWidgets('Production Configuration', (tester) async {
    //Choose the active environment
    Injector.env = env.PROD;
    await tester.pumpWidget(MyApp());

    expect(find.text('Production configuration'), findsOneWidget);
    expect(configuration.state.primaryColor, Colors.blue);
  });
}
```

Here you find the full operational test ([link](https://github.com/GIfatahTH/states_rebuilder/tree/master/states_rebuilder_package/test/injected_a_to_z/09-flaver_and_environment_test.dart))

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
