With `states_rebuilder`, you can perform side effects that require a BuildContext without being forced to be in the widget tree.

In order for states_rebuilder to navigate and display dialogs without a `BuildContext`, we need to set the` navigatorKey` of the` MaterialApp` widget and assign it to` RM.navigate.navigatorKey`.

```dart
MaterialApp(
  //set the navigator key
  navigatorKey: RM.navigate.navigatorKey,
..
)
```

## Navigation
 
states_rebuilder follows the naming convention as in Flutter SDK, with one minor change:
* In Flutter `push` becomes `to` in states_rebuilder.
* In Flutter `pop` becomes `back` in states_rebuilder.

1- push a route:
```dart
 RM.navigate.to(NextPage()); //Flutter: push
```
2- push a named route:
```dart
 RM.navigate.toName('route-name'); //Flutter: pushNamed
```
3- push a route and replace the current one:
```dart
 RM.navigate.toReplacement(NextPage()); //Flutter: pushReplacement
```
4- push a route and replace the current one:
```dart
 RM.navigate.toReplacementNamed('route-name'); //Flutter: pushReplacementNamed
```
5- push a route and remove util the route of the given name:
```dart
 RM.navigate.toAndRemoveUntil(NextPage(), 'previous-route-name'); //Flutter: pushAndRemoveUntil
 //
 // if 'route-name' is omitted, all previous routes are removed
 RM.navigate.toAndRemoveUntil(NextPage());  //The route stack contains only NextPage.
```
6- push named route and remove util the route of the given name:
```dart
 RM.navigate.toNamedAndRemoveUntil('route-name', 'previous-route-name'); //Flutter: pushNamedAndRemoveUntil
 //
 // if 'route-name' is omitted, all previous routes are removed
 RM.navigate.toNamedAndRemoveUntil(NextPage());//The route stack contains only NextPage.
```
7- pop a route:
```dart
 RM.navigate.back();//Flutter: pop
```

8- pop all routes until we reach a previous route name:
```dart
 RM.navigate.backUntil(''previous-route-name''); //Flutter: popUntil
```
9- pop the current route and push to a named route:
```dart
 RM.navigate.backAndToNamed(''previous-route-name''); //Flutter: popAndPushNamed
```
10- For any other navigation option, you can use the navigatorState exposed by states_rebuilder:
example:
```dart
 RM.navigate.navigatorState.pushNamedAndRemoveUntil<T>(
      'newRouteName',
      (route) => false,
    )
```
## Dialogs and Sheets
Dialogs when displayed are pushed into the route stack. It is for this reason, in states_rebuilder, dialogs are treated as navigation:

In Flutter to show a dialog:
```dart
showDialog<T>(
    context: navigatorState.context,
    builder: (_) => Dialog(),
);
```
In states_rebuilder to show a dialog:

```dart
RM.navigate.toDialog(Dialog());
```
For sure, states_rebuilder is less boilerplate, but it is also more intuitive.
In states_rebuilder we make it clear that we are navigating to the dialog, so to close a dialog, we just pop it from the route stack.

So states_rebuilder follows the naming convention as in Flutter SDK, with the change from `show` in Flutter to` to` in states_rebuilder.

1- Show a material dialog:
```dart
 RM.navigate.toDialog(DialogWidget());//Flutter: showDialog
```

2- Show a cupertino dialog:
```dart
 RM.navigate.toCupertinoDialog(CupertinoDialogWidget());//Flutter: showCupertinoDialog
```

3- Show a cupertino dialog:
```dart
 RM.navigate.toBottomSheet(BottomSheetWidget());//Flutter: showModalBottomSheet
```

4- Show a cupertino dialog:
```dart
 RM.navigate.toCupertinoModalPopup(CupertinoModalPopupWidget());//Flutter: showCupertinoModalPopup
```
5- For all other dialogs, menus, bottom sheets, not mentioned here, you can use is as defined by flutter using `RM.context`:
example:
```dart
 showSearch(
     context: RM.context, 
     delegate: MyDelegate(),
 )
```

## Show bottom sheets, snackBars and drawers that depend on the scaffolding

Some side effects require a BuildContext of a scaffold child widget.

In state_states_rebuilder to be able to display them outside the widget tree without explicitly specifying the BuildContext, we need to tell states_rebuild which BuildContext to use first.

This can be done either:
  
```dart
     onPressed: (){
      RM.scaffoldShow.context= context;
      RM.scaffoldShow.bottomSheet(...);
     }
```
Or 

```dart
    onPressed: (){
    modelRM.setState(
      (s)=> doSomeThing(),
      context: context,
      onData: (_,__){
        RM.scaffoldShow.bottomSheet(...);
      )
    }
  }
```

If you have one of the states_rebuilder widgets that is a child of the `Scaffold`, you no longer need to specify a `BuildContext`. The `BuildContext` of this widget will be used.

Since `SnackBars`, for example, depend on `ScaffoldState` and aren't pushed to the route stack, we don't treat them as navigation like we did with dialogs.

To distinguish them from Dialogs and to emphasize that they need a Scaffold-related `BuildContext`, we use `RM.scaffoldShow` instead of `RM.navigate`.

1- Show a persistent bottom sheet:
```dart
 RM.scaffoldShow.bottomSheet(BottomSheetWidget());//Flutter: Scaffold.of(context).showBottomSheet
```
2- Show a snackBar:
```dart
 RM.scaffoldShow.snackBar(SnackBarWidget());//Flutter: Scaffold.of(context).showSnackBar
```
3- Open a drawer:
```dart
 RM.scaffoldShow.openDrawer();//Flutter: Scaffold.of(context).openDrawer
```

4- Open a end drawer:
```dart
 RM.scaffoldShow.openEndDrawer();//Flutter: Scaffold.of(context).openEndDrawer
```
5- For any thing, not mentioned here, you can use the scaffoldState exposed by states_rebuilder.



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
    navigatorStateFromOnData = RM.navigate.navigatorState;

    //Navigation
    // RM.navigate.to(Page1());

    //show Alert Dialog
    RM.navigate.toDialog(
      AlertDialog(
        content: Text('Alert'),
      ),
    );
  },

  onError: (e, s) {
    RM.scaffoldShow.snackBar(
      SnackBar(content: Text(e.message)),
    );
  },

  //valid for onError, onWaiting, onDisposed and onInitialized
);
```

## test

```dart
void main() {

  testWidgets(
    'get BuildContext, navigatorState and showDialog',
    (tester) async {
      final widget = MaterialApp(
        //set the navigator key
        navigatorKey: RM.navigate.navigatorKey,
        home: Builder(
          builder: (context) {
            return Text(model.state.toString());
          },
        ),
      );

      await tester.pumpWidget(widget);

      //we get navigator state
      expect(RM.navigate.navigatorState, isNotNull);
      
      //Change state
      model.state++;
      await tester.pump();

      //We verify that when the onData is execute, it get the provided context
      expect(contextFromOnData, isNotNull);
      //and the navigatorState
      expect(navigatorStateFromOnData, isNotNull);

      //Expect to see an AlertDialog from onData (outside the widget tree)
      expect(find.byType(AlertDialog), findsOneWidget);
    },
  );

  testWidgets(
    'get ScaffoldState from setStat ',
    (tester) async {
      final widget = MaterialApp(
        navigatorKey: RM.navigate.navigatorKey,
        home: Scaffold(
          body: Column(
            children:[
              Text(
                model.state.toString(),
              ),
              Builder(
                builder: (context) {
                  return RaisedButton(
                    onPressed: () {
                      //setState and throw an Exception
                      model.setState(
                        (s) => throw Exception('An error!'),
                        context: context,
                      );
                    },
                  );
                },
              )
            ],
          ),
        ),
      );

      await tester.pumpWidget(widget);
      expect(find.byType(SnackBar), findsNothing);

      //Top on the RaisedButton
      await tester.tap(find.byType(RaisedButton));
      await tester.pump();
      //Yes we see a SnackBar called from onError outside the widget tree
      expect(find.byType(SnackBar), findsOneWidget);
      expect(find.text('An error!'), findsOneWidget);
    },
  );

  testWidgets(
    'get ScaffoldState from StateBuilder ',
    (tester) async {
      final widget = MaterialApp(
        home: Scaffold(
          //an observer is defined under Scaffold. Its BuildContext is used
          body: model.rebuilder(
            () => Text(
              model.state.toString(),
            ),
          ),
        ),
      );

      await tester.pumpWidget(widget);
      expect(RM.scaffoldShow.scaffoldState, isNotNull);
      expect(RM.context, isNotNull);
    },
  );
```

Here you find the full operational test ([link](https://github.com/GIfatahTH/states_rebuilder/tree/master/states_rebuilder_package/test/injected_a_to_z/11-side_effects_without_context_test.dart))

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
