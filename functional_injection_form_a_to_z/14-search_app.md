In this example we will show a list of users matching the input search query. The search query is debounced by 500 milliseconds.


Let's use this fake searchRepository
```dart
class SearchRepository {
  //
  Future<List<String>> getUsers(String param) async {
    await Future.delayed(Duration(seconds: 1));
    return _data.where((e) => e.startsWith(param)).toList();
  }

  final _data = [
    'Dorie Nelligan',
    'Janine Pettey',
    'Ji Hadsell',
    'Palmer Deatherage',
    'Dionne Hakala',
    'Lyndon Fabry',
    'Frieda Huneke',
    'Lakeesha Walts',
    'Cherelle Kenyon',
    'Janine Ballin',
  ];
}
```

## Injection
```dart
//Inject the SearchRepository
final searchRepo = RM.inject(() => SearchRepository());

//Inject the query (Here is a String but can be any Class with multiple query parameters)
final Injected<String> query = RM.inject(
  () => '',
  //onData is called when the query is changed successfully.
  //fetchedData is refresh which means :
  // - any pending future will be canceled.
  // - a new search request is called
  onData: (_) => fetchedUsers.refresh(),
);

//Inject the list of fetched user
final fetchedUsers = RM.injectFuture(
  () => searchRepo.state.getUsers(query.state),
);
```
## UI

```dart
class UserSearcher extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Directionality(
      textDirection: TextDirection.ltr,
      child: query.rebuilder(
        () {
          return query.state.isEmpty
              ? Text('Please enter a user name!')
              : fetchedUsers.whenRebuilderOr(
                  onWaiting: () => CircularProgressIndicator(),
                  builder: () {
                    return Column(
                      children: fetchedUsers.state.map((e) => Text(e)).toList(),
                    );
                  },
                );
        },
      ),
    );
  }
}
```

## test
```dart
//This should be the onChanged of a TextFiled
void _onChanged(String value) {
  query.setState(
    (s) => value,
    debounceDelay: 500,
  );
}
```

```dart

void main() {
  testWidgets('initial build', (tester) async {
    await tester.pumpWidget(UserSearcher());
    //As query is empty we see 'Please enter a user name!'
    expect(find.text('Please enter a user name!'), findsOneWidget);
  });

  testWidgets('Search works', (tester) async {
    await tester.pumpWidget(UserSearcher());

    //Enter the letter 'D'
    _onChanged('D');
    await tester.pump();
    //Nothing is changed we must wait for the delay of debounce
    expect(find.byType(CircularProgressIndicator), findsNothing);
    //After 500 ms
    await tester.pump(Duration(milliseconds: 500));
    //The search started
    expect(find.byType(CircularProgressIndicator), findsOneWidget);
    //After one second
    await tester.pump(Duration(seconds: 1));
    //We get two user that starts with 'D'
    expect(find.byType(Text), findsNWidgets(2));
    expect(find.text('Dorie Nelligan'), findsOneWidget);
    expect(find.text('Dionne Hakala'), findsOneWidget);
  });

  testWidgets('Search is debounced', (tester) async {
    await tester.pumpWidget(UserSearcher());

    //Search for 'J'
    _onChanged('J');
    await tester.pump();
    expect(find.byType(CircularProgressIndicator), findsNothing);
    //The delay of debounce
    await tester.pump(Duration(milliseconds: 500));
    expect(find.byType(CircularProgressIndicator), findsOneWidget);
    await tester.pump(Duration(seconds: 1));
    //We expect to have three result
    expect(find.byType(Text), findsNWidgets(3));
    expect(find.text('Janine Pettey'), findsOneWidget);
    expect(find.text('Ji Hadsell'), findsOneWidget);
    expect(find.text('Janine Ballin'), findsOneWidget);

    //Search for 'Ja
    _onChanged('Ja');
    //before the end of debounce time
    await tester.pump(Duration(milliseconds: 400));
    //we still have the last three result
    expect(find.byType(Text), findsNWidgets(3));

    //update the search
    _onChanged('Jan');
    await tester.pump(Duration(milliseconds: 400));
    expect(find.byType(Text), findsNWidgets(3));
    //update the search before the end of debounce time
    _onChanged('Jani');
    //After the debounce time the search start
    await tester.pump(Duration(milliseconds: 500));
    expect(find.byType(CircularProgressIndicator), findsOneWidget);
    await tester.pump(Duration(seconds: 1));
    //We get two result
    expect(find.byType(Text), findsNWidgets(2));
    expect(find.text('Janine Pettey'), findsOneWidget);
    expect(find.text('Ji Hadsell'), findsNothing);
    expect(find.text('Janine Ballin'), findsOneWidget);
  });
}
```


Here you find the full operational test ([link](https://github.com/GIfatahTH/states_rebuilder/tree/master/states_rebuilder_package/test/injected_a_to_z/14-search_app_test.dart))

To see more complete apps, link to: 
* [**GitHub use search app**](https://github.com/GIfatahTH/states_rebuilder/tree/master/examples/011-github_search_app)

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
