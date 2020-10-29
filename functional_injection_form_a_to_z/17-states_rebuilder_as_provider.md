## States_rebuilder as Provider.

You can use states_rebuilder similar to the Provider package as it relies on `InheritedWidget` to rebuild listeners. This can be done without the limitation of provider as in defining tow provider with the same type.

Let's define three injected model with the same type

```dart
final counter1 = RM.inject<int>(() => 10);
final counter2 = RM.inject<int>(() => 20);
final counter3 =
    RM.injectFuture<int>(() => Future.delayed(Duration(seconds: 1), () => 30));
```

```dart
class _App extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    //Nested injection
     return counter1.inherited(
       builder: (context) => counter2.inherited(
         builder: (context) => counter3.inherited(
           builder: (context) => _MyHomePage(),
         ),
       ),
     );
    //OR  Simply
    return [counter1, counter2, counter3].inherited(
      builder: (context) => _MyHomePage(),
    );
  }
}

class _MyHomePage extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Directionality(
        textDirection: TextDirection.ltr,
        child: Column(
          children: [
            Text('counter1: ${counter1.of(context)}'),
            Text('counter2: ${counter2.of(context)}'),
            if (counter3.of(context) != null)
              Text('counter3: ${counter3.of(context)}')
            else
              CircularProgressIndicator(),
          ],
        ));
  }
}
```
To mutate the state and notify listener, we just use the injected model as we are used to use. For example if we want to increment counter1:

```dart
onPressed(){
    counter1.state++; 
}
```


### Test
```dart
void main() {
  testWidgets('should get the right state without been mixed with type',
      (tester) async {
    await tester.pumpWidget(_App());
    //initial build
    expect(find.text('counter1: 10'), findsOneWidget);
    expect(find.text('counter2: 20'), findsOneWidget);
    //counter3 is waiting
    expect(find.byType(CircularProgressIndicator), findsOneWidget);
    expect(find.text('counter3: 30'), findsNothing);
    //after one second
    await tester.pump(Duration(seconds: 1));
    expect(find.text('counter3: 30'), findsOneWidget);
    //
    //increment the first counter
    counter1.state++;
    await tester.pump();
    expect(find.text('counter1: 11'), findsOneWidget); // change here
    expect(find.text('counter2: 20'), findsOneWidget);
    expect(find.text('counter3: 30'), findsOneWidget);
    //
    //increment the second counter
    counter2.state++;
    await tester.pump();
    expect(find.text('counter1: 11'), findsOneWidget);
    expect(find.text('counter2: 21'), findsOneWidget); // change here
    expect(find.text('counter3: 30'), findsOneWidget);
    //
    //increment the third counter
    counter3.state++;
    await tester.pump();
    expect(find.text('counter1: 11'), findsOneWidget);
    expect(find.text('counter2: 21'), findsOneWidget);
    expect(find.text('counter3: 31'), findsOneWidget); // change here
  });
}
```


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