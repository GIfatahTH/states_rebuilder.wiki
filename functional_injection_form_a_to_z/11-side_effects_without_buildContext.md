With `states_rebuilder`, you can perform side effects that require a BuildContext without being forced to be in the widget tree.

The idea is that `states_rebuilder` gets a valid `BuildContext` from (By order)
 * The `BuildContext` of the called `setState`.
 * The last added `StateBuilder` (or `WhenRebuild`, `WhenRebuildOR` or `Injector`).

Let's see that in action.

```dart
//Variables used to test that a valid BuildContext is obtained inside the onData callback,
BuildContext contextFromOnData;
NavigatorState navigatorStateFromOnData;


final model = RM.inject<int>(
  () => 0,
  onData: (data) {
    //Here is the right place to call side effects that uses the BuildContext
    contextFromOnData = RM.context;
    //Navigation
    navigatorStateFromOnData = RM.navigator;
    //show Alert Dialog
    showDialog(
      context: RM.context,
      builder: (context) {
        return AlertDialog(
          content: Text('Alert'),
        );
      },
    );
  },

  //valid for onError, onWaiting, onDisposed and onInitialized
);
```

## test

```dart
void main() {
  testWidgets(
    'If no states_rebuilder widget is used return null',
    (tester) async {
      final widget = MaterialApp(
        home: Text(model.state.toString()),
      );

      await tester.pumpWidget(widget);
      //No `BuildContext` is found.
      //you have to use one of the following widgets: `UseInjected`, `StateBuilder`, `WhenRebuilder`, `WhenRebuilderOR` or `Injector
      expect(RM.context, null);
    },
  );

  testWidgets(
    'get BuildContext, navigatorState form setState',
    (tester) async {
      final widget = MaterialApp(
        home: Builder(
          builder: (context) {
            return Column(
              children: [
                Text(model.state.toString()),
                RaisedButton(
                  onPressed: () {
                    model.setState(
                      (s) => s + 1,
                      //Here we tell setStat to use this context for side effects.
                      context: context,
                      silent: true,
                    );
                  },
                  child: Text('Tap here'),
                )
              ],
            );
          },
        ),
      );

      await tester.pumpWidget(widget);
      //Tap on the RaisedButton
      await tester.tap(find.byType(RaisedButton));
      await tester.pump();
      //We verify that when the onData is execute, it get the provided context
      expect(contextFromOnData, isNotNull);
      //we get navigator state
      expect(navigatorStateFromOnData, isNotNull);
      //
      //Expect to see an AlertDialog
      expect(find.byType(AlertDialog), findsOneWidget);
    },
  );
  testWidgets(
    'get BuildContext, navigatorState from StateBuilder ',
    (tester) async {
      final widget = MaterialApp(
        home: model.rebuilder(() => Text(model.state.toString())),
      );

      await tester.pumpWidget(widget);

      expect(RM.context, isNotNull);
      expect(RM.navigator, isNotNull);
      //Scaffold.of() called with a context that does not contain a Scaffold.
      expect(() => RM.scaffold, throwsFlutterError);
    },
  );

  testWidgets(
    'get ScaffoldState ',
    (tester) async {
      final widget = MaterialApp(
        home: Scaffold(
          body: model.rebuilder(
            () => Text(
              model.state.toString(),
            ),
          ),
        ),
      );

      await tester.pumpWidget(widget);

      expect(RM.context, isNotNull);
      expect(RM.navigator, isNotNull);
      expect(RM.scaffold, isNotNull);
    },
  );
}
```

Here you find the full operational test ([link](https://github.com/GIfatahTH/states_rebuilder/tree/master/tree/master/states_rebuilder_package/test/injected_a_to_z/11-side_effects_without_context_test.dart))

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
7. [Mutable state management](07-mutable_state_management)
8. [Immutable state management](08-immutable_state_management)
9. [Flavors and Development environments](09_flavor)
10. [Undo / redo a state](10-undo_redo_state)
11. [Side effects without BuildContext](11-side_effects_without_buildContext)
12. [Timer example](12.timer)
13. [countdown timer example](13-count_down_timer)
14. [Search app](14-search_app)
15. [Localizations example](15-localizations)
16. [Localizations with plurals example](16-localizations_with_plurals)
17. [Exceptions](17-exceptions)
18. [Debugging](18-debug_printing)