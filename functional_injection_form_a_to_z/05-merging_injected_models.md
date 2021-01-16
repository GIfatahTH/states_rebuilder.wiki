With state_rebuilder, you can listen to a collection of injected models and expose an combined state: 

- using rebuiler:
```dart
[model1, model2, ... modelN].rebuilder((){
  //Called if any of the injected models emits notification with data
  return MyWidget();
})
```
- Using whenRebuilder and whenRebuilderOr:
```dart
[model1, model2, ... modelN].whenRebuilder(
  onWait: (){
    //called if any model is waiting
    return Text('Idle');
  },
  onError: (error){
    //called if no model is waiting
    //and if any model has error
    return Text('Idle');
  },
  onIdle: (){
    //called if no model is waiting or has error
    //and if any model is idle
    return Text('Idle');
  },
  onData: error){
    //call if all models have data without error
    return Text('Idle');
  },
  (){
})
```
One use case, is if your app has many plugins and need to display a splash screen until all of them are successfully initialized.

Here is an example:

```dart
//plugin1 takes one seconds to initialized.
final plugin1 = RM.injectFuture(
  () => Future.delayed(Duration(seconds: 1), () => 'plugin1 is initialized'),
  // debugPrintWhenNotifiedPreMessage: 'plugin1',
);
//plugin2 takes two seconds to initialized.
final plugin2 = RM.injectFuture(
  () => Future.delayed(Duration(seconds: 2), () => 'plugin2 is initialized'),
  // debugPrintWhenNotifiedPreMessage: 'plugin2',
);

class App extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Directionality(
        textDirection: TextDirection.ltr,
        //whenRebuilder listens to both plugin and exposes a merged state
        child: [plugin1, plugin2].whenRebuilder(
          onIdle: () => Text('Idle'),
          //called if at least on plugin is waiting.
          onWaiting: () => Text('Waiting'),
          //called if no plugin is waiting and at least on of them has error
          onError: (error) => Text('error'),
          //called if both plugins have been initialized successfully
          onData: () {
            //Here it is safe to use our plugins
            return Column(
              children: [
                Text(plugin1.state),
                Text(plugin2.state),
              ],
            );
          },
        ));
  }
}

void main() {
  testWidgets('Initialization', (tester) async {
    await tester.pumpWidget(App());
    //At start the onWait splash screen is displayed
    expect(find.text('Waiting'), findsOneWidget);
    //
    //After one seconds
    await tester.pump(Duration(seconds: 1));
    //we still seeing the splash screen
    expect(find.text('Waiting'), findsOneWidget);
    //plugin1 is initialized successfully
    expect(plugin1.hasData, isTrue);
    //But plugin2 is still initializing
    expect(plugin2.isWaiting, isTrue);
    //
    //after an other half seconds (Total time: 1.5 seconds)
    await tester.pump(Duration(milliseconds: 500));
    //we still seeing the splash screen
    expect(find.text('Waiting'), findsOneWidget);
    //
    //after an other half seconds (Total time: 2 seconds)
    await tester.pump(Duration(milliseconds: 500));
    //Both plugins  are initialized successfully
    expect(find.text('plugin1 is initialized'), findsOneWidget);
    expect(find.text('plugin2 is initialized'), findsOneWidget);
  });
}
```

Here you find the full operational test ([link](https://github.com/GIfatahTH/states_rebuilder/tree/master/states_rebuilder_package/test/injected_a_to_z/04-merge_injected_models_test.dart))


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