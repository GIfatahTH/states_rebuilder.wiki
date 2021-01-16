

Fetching a list of items from a backend service, parsing each item To a Widget, displaying it, and performing CRUD operations is a common task in the life of a programmer.

Items are of the same `Widget` type and `state` type, so getting the right state of an item will depend on its position in the widget tree; (The `state` is scoped). Speaking of the position in the widget tree, we implicitly refer to `BuildContext` which contains information about the position of a widget in the widget tree. Likewise, getting the state using `BuildContext` is exactly what `InheritedWidget` is designed for.

Imagine we fetched a list of items and got a list of them:

```dart
//fetched list of ItemData
final List<ItemData> items = [itemData1, itemData2, itemData3, ...];
```
Using `ListView`, we can iterate over each item and render it:

```dart
return ListView.builder(
    itemCount: items.length,
    itemBuilder: (BuildContext context, int index) {
      return ItemWidget(items[index]); //We can not use const here. See later for comparison
    }
)
```
We want to access an item's state from any child widget of `ItemWidget` without having to pass it through a chain of constructors. If you have some experience with Flutter, you might know this is the right place to use `InheritedWidget`.

In states_rebuilder, we build on the concept of `InheritedWidget` to get what we call widget aware injected model.

First, we declare a global injected model to represent a single item.

```dart
//Think to this a a global template to be used by items
final itemData = RM.inject<ItemData>(()=> null);
//null here because items are populated inside the ListView not here
```
In the `ListVew`: 

```dart
return ListView.builder(
    itemCount: items.length,
    itemBuilder: (BuildContext context, int index) {
      //invoke the inherited method on the global itemData
      return itemData.inherited(
          //How the state of an item is obtained from the list of items
          stateOverride : ()=> items[index],
          //The builder method. Notice we can use const here, which is a big performance gain
          builder: (BuildContext context)=>  const ItemWidget()
      )
    }
)
```

To get the injected state, in a child widget of `ItemWidget`, we use :

```dart
//calling the of method on the global itemData will get the right state using InheritedWidget
//The Element owner of the BuildContext will not listen to the injected model
final Injected<ItemData> itemState = itemData.of(context);

//Or 
//calling the of method on the global itemData will get the right state using InheritedWidget
//The Element owner of the BuildContext will be add to listeners of the injected model.
//When the itemState emits a notification, the Element will rebuild
final ItemData itemState = itemData.call(context);
//call can be removed
final ItemData itemState = itemData(context);

```

As you can see, the global `itemData` injected model, is used to inject the model in the widget tree using `inherited` method and at the same time is used to get the state using the `of` method.

The global injected model as more options:

* `itemData` has `onWaiting`, `onError` and `onData` callbacks.
    ```dart
    final Injected<Todo> itemData = RM.inject(
        () => null,
        onWaiting: (){
            //Called if at least one item state is waiting
            print('onWaiting');
        }
        onError: (e, s) {
            //Called if at least one item state throws an error
            print('error');
        },
        onData: (item)  (){
            //Called if all item items has data and exposed the item state of the item emitting data
            print('onData');
            //The right pace to update the whole item list
        }
    );
    ```
* Refreshing the global `itemData` state, all item state will be refreshed.
  As `ItemWidget` are constructed with `const` modifier, they will not rebuild when their parent widget rebuild.
  In case we want to reinject the item state and rebuild their listeners, we simply call the refresh method on the global `itemData`.
  ```dart
  itemData.refresh();
  //All the states of the elements are recalculated, and those modified, their auditor is notified to rebuild
  ```  

## `InheritedWidget` limitation
As we know `InheritedWidget` cannot cross route boundary, unless it is defined above the `MaterielApp` widget (which s a non practical case).

After navigation, the `BuildContext` connection loses the connection with the `InheritedWidgets` defined in the old route. To overcome this shortcoming, with state_rebuilder, we can reinject the state to the next route:

```dart
RM.navigate.to(
  itemData.reInherited(
     // Pass the current context
     context : context,
     //The builder method, Notice we can use const here, which is a big performance gain
     builder: (BuildContext context)=>  const NewItemDetailedWidget()
  )
)
```

# Example :
## Sync Counter:

Let's start with this simple immutable Counter class:
```dart
class Counter {
  final String id;
  int value;
  Counter({this.id, this.value});
  Counter increment() => copyWith(id, value + 1);

  Counter copyWith(String id, int value) {
    return Counter(
      id: id ?? this.id,
      value: value ?? this.value,
    );
  }

  @override
  bool operator ==(Object o) {
    if (identical(this, o)) return true;

    return o is Counter && o.id == id && o.value == value;
  }

  @override
  int get hashCode => id.hashCode ^ value.hashCode;
}
```
Suppose we get a list of those Counter from a backend service:

```dart
List<Counter> _listOfCounters; //Will be initialized id setUp method
```

Injecting a global Counter object:

```dart
//Global reference to the injected state item
final injectedCounter = RM.inject<Counter>(
  () => null,
  onWaiting: () {
    //Called if any of the counter item is waiting
    print('onWaiting');
  },
  onError: (err, stack) {
    //Called if any of the counter item has error
    print('onWaiting');
  },
  onData: (counter) {
    //Called if all items have data
    //
    //Whenever any of the counter items state is changed this onData is invoked,
    //with the new value of the counter item.
    //
    //get the index of the counter item
    final index = _listOfCounters.indexOf(
      _listOfCounters.firstWhere((e) => e.id == counter.id),
    );
    //
    //update the _listOfCounters
    _listOfCounters[index] = counter;
  },
);
```
This is the simple UI

```dart

//Use in test to track the number of rebuild of counter item widgets
Map<String, int> numberOfRebuild;

class _App extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      navigatorKey: RM.navigate.navigatorKey,
      home: Scaffold(
        body: Column(
          //Colum here can be replaced with ListView.builder
          //I use Column for the sake of clarity
          children: [
            injectedCounter.inherited(
              state: () => _listOfCounters[0],
              builder: (_) => const CounterItem(),
            ),
            injectedCounter.inherited(
              state: () => _listOfCounters[1],
              builder: (_) => const CounterItem(),
            ),
            injectedCounter.inherited(
              state: () => _listOfCounters[2],
              builder: (_) => const CounterItem(),
            ),
          ],
        ),
      ),
    );
  }
}

class CounterItem extends StatelessWidget {
  const CounterItem();
  Widget build(BuildContext context) {
    final counter = injectedCounter.of(context);
    return Row(
      children: [
        counter.rebuilder(
          () {
            //count the number of rebuild
            numberOfRebuild[counter.state.id] =
                numberOfRebuild[counter.state.id] + 1;
            return Text('${counter.state.id}: ${counter.state.value}');
          },
        ),
        RaisedButton(
          key: Key(counter.state.id),
          onPressed: () => counter.setState((s) => s.increment()),
          child: Text(counter.state.id),
        ),
        RaisedButton(
          key: Key('Navigate to ' + counter.state.id),
          onPressed: () {
            RM.navigate.to(
              counter.reInherited(
                context: context,
                builder: (context) => const CounterItemDetailed(),
              ),
            );
          },
          child: Text('Navigate to counter detailed'),
        )
      ],
    );
  }
}

//Detailed counter. used to test the availability of inherited counter state
//in a new route page
class CounterItemDetailed extends StatelessWidget {
  const CounterItemDetailed();
  @override
  Widget build(BuildContext context) {
    final counter = injectedCounter.of(context);
    return Text('Detailed of ${counter.state.id}: ${counter.state.value}');
  }
}
```

##Test

```dart

void main() {
  setUp(() {
    numberOfRebuild = {
      'counter1': 0,
      'counter2': 0,
      'counter3': 0,
    };
    _listOfCounters = [
      Counter(id: 'counter1', value: 0),
      Counter(id: 'counter2', value: 0),
      Counter(id: 'counter3', value: 0),
    ];
  });
  testWidgets('initial build', (tester) async {
    await tester.pumpWidget(_App());
    //We expect to see three CounterItem widgets
    expect(find.byType(CounterItem), findsNWidgets(3));
    //
    expect(find.text('counter1: 0'), findsOneWidget);
    expect(find.text('counter2: 0'), findsOneWidget);
    expect(find.text('counter3: 0'), findsOneWidget);
    //
    //All counter widget are rebuilt one time (the initial rebuild)
    expect(numberOfRebuild['counter1'], 1);
    expect(numberOfRebuild['counter2'], 1);
    expect(numberOfRebuild['counter3'], 1);
  });

  testWidgets('increment counter1', (tester) async {
    await tester.pumpWidget(_App());

    await tester.tap(find.byKey(Key('counter1')));
    await tester.pump();

    //
    expect(find.text('counter1: 1'), findsOneWidget);
    expect(find.text('counter2: 0'), findsOneWidget);
    expect(find.text('counter3: 0'), findsOneWidget);

    // Only the the counter1 widget is rebuilt
    expect(numberOfRebuild['counter1'], 2);
    expect(numberOfRebuild['counter2'], 1);
    expect(numberOfRebuild['counter3'], 1);
    //
    //_listOfCounters is updated
    expect(_listOfCounters[0].value, 1);
    expect(_listOfCounters[1].value, 0);
    expect(_listOfCounters[2].value, 0);
  });

  testWidgets('increment counter2', (tester) async {
    await tester.pumpWidget(_App());

    await tester.tap(find.byKey(Key('counter2')));
    await tester.pump();

    //
    expect(find.text('counter1: 0'), findsOneWidget);
    expect(find.text('counter2: 1'), findsOneWidget);
    expect(find.text('counter3: 0'), findsOneWidget);

    // Only the the counter2 widget is rebuilt
    expect(numberOfRebuild['counter1'], 1);
    expect(numberOfRebuild['counter2'], 2);
    expect(numberOfRebuild['counter3'], 1);
    //
    //_listOfCounters is updated
    expect(_listOfCounters[0].value, 0);
    expect(_listOfCounters[1].value, 1);
    expect(_listOfCounters[2].value, 0);
  });

  testWidgets('increment counter3', (tester) async {
    await tester.pumpWidget(_App());

    await tester.tap(find.byKey(Key('counter3')));
    await tester.pump();

    //
    expect(find.text('counter1: 0'), findsOneWidget);
    expect(find.text('counter2: 0'), findsOneWidget);
    expect(find.text('counter3: 1'), findsOneWidget);

    // Only the the counter3 widget is rebuilt
    expect(numberOfRebuild['counter1'], 1);
    expect(numberOfRebuild['counter2'], 1);
    expect(numberOfRebuild['counter3'], 2);
    //
    //_listOfCounters is updated
    expect(_listOfCounters[0].value, 0);
    expect(_listOfCounters[1].value, 0);
    expect(_listOfCounters[2].value, 1);
  });

  testWidgets('refresh injected counter', (tester) async {
    await tester.pumpWidget(_App());
    //We expect to see three CounterItem widgets
    expect(find.byType(CounterItem), findsNWidgets(3));
    //
    expect(find.text('counter1: 0'), findsOneWidget);
    expect(find.text('counter2: 0'), findsOneWidget);
    expect(find.text('counter3: 0'), findsOneWidget);
    //
    //All counter widget are rebuilt one time (the initial rebuild)
    expect(numberOfRebuild['counter1'], 1);
    expect(numberOfRebuild['counter2'], 1);
    expect(numberOfRebuild['counter3'], 1);

    //Let's imagine _listOfCounters is updated
    _listOfCounters = [
      Counter(id: 'counter1', value: 1), // 1 instead of 0
      Counter(id: 'counter2', value: 1),
      Counter(id: 'counter3', value: 1),
    ];
    //Because CounterItem are const, they will not rebuild even if
    //a parent widget rebuild. [This is how const optimize rebuild]

    //To fore CounterItem to rebuild we call refresh method on the injectedCounter
    injectedCounter.refresh();
    await tester.pump();
    expect(find.text('counter1: 1'), findsOneWidget);
    expect(find.text('counter2: 1'), findsOneWidget);
    expect(find.text('counter3: 1'), findsOneWidget);
  });

  testWidgets(
      'Inherited counter state is available in a new route using reInherit',
      (tester) async {
    await tester.pumpWidget(_App());
    //We expect to see three CounterItem widgets
    await tester.tap(find.byKey(Key('counter1')));
    await tester.pump();
    expect(find.text('counter1: 1'), findsOneWidget);
    //
    //Tap to navigate to new route
    await tester.tap(find.byKey(Key('Navigate to counter1')));
    await tester.pumpAndSettle();
    //We are in the detailed screen
    expect(find.byType(CounterItemDetailed), findsOneWidget);
    //And we get the counter1 state using the context.
    expect(find.text('Detailed of counter1: 1'), findsOneWidget);
  });
}
```

Here you find the full operational test ([link](https://github.com/GIfatahTH/states_rebuilder/tree/master/states_rebuilder_package/test/injected_a_to_z/17-inherited_inject_test.dart))

## Sync Counter:
The same example using async method
```dart

bool _shouldThrow = false;

class Counter {
  final String id;
  int value;
  Counter({this.id, this.value});
  Future<Counter> increment() async => Future.delayed(
        Duration(seconds: 1),
        () => _shouldThrow
            ? throw Exception('$id error')
            : copyWith(id, value + 1),
      );

  Counter copyWith(String id, int value) {
    return Counter(
      id: id ?? this.id,
      value: value ?? this.value,
    );
  }

  @override
  bool operator ==(Object o) {
    if (identical(this, o)) return true;

    return o is Counter && o.id == id && o.value == value;
  }

  @override
  int get hashCode => id.hashCode ^ value.hashCode;
}

List<Counter> _listOfCounters; //Will be initialized id setUp method

//Global reference to the injected state item
final injectedCounter = RM.inject<Counter>(
  () => null,
  onWaiting: () {
    //Called if any of the counter item is waiting
  },
  onError: (err, stack) {
    //Called if any of the counter item has error
  },
  onData: (counter) {
    //Called if all items have data
    //
    //Whenever any of the counter items state is changed this onData is invoked,
    //with the new value of the counter item.
    //
    //get the index of the counter item
    final index = _listOfCounters.indexOf(
      _listOfCounters.firstWhere((e) => e.id == counter.id),
    );
    //
    //update the _listOfCounters
    _listOfCounters[index] = counter;
  },
);

//Use in test to track the number of rebuild of counter item widgets
Map<String, int> numberOfRebuild;

class _App extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Directionality(
      textDirection: TextDirection.ltr,
      child: Column(
        //Colum here can be replaced with ListView.builder
        //I use Column for the sake of clarity
        children: [
          injectedCounter.inherited(
            state: () => _listOfCounters[0],
            builder: (_) => const CounterItem(),
          ),
          injectedCounter.inherited(
            state: () => _listOfCounters[1],
            builder: (_) => const CounterItem(),
          ),
          injectedCounter.inherited(
            state: () => _listOfCounters[2],
            builder: (_) => const CounterItem(),
          ),
        ],
      ),
    );
  }
}

class CounterItem extends StatelessWidget {
  const CounterItem();
  Widget build(BuildContext context) {
    final counter = injectedCounter.of(context);
    return Row(
      children: [
        counter.whenRebuilderOr(
          onWaiting: () => Text('${counter.state.id}: isWaiting'),
          onError: (e) => Text('${counter.state.id}: hasError'),
          builder: () {
            //count the number of rebuild
            numberOfRebuild[counter.state.id] =
                numberOfRebuild[counter.state.id] + 1;
            return Text('${counter.state.id}: ${counter.state.value}');
          },
        ),
        RaisedButton(
          key: Key(counter.state.id),
          onPressed: () => counter.setState((s) => s.increment()),
          child: Text(counter.state.id),
        )
      ],
    );
  }
}

void main() {
  setUp(() {
    numberOfRebuild = {
      'counter1': 0,
      'counter2': 0,
      'counter3': 0,
    };
    _listOfCounters = [
      Counter(id: 'counter1', value: 0),
      Counter(id: 'counter2', value: 0),
      Counter(id: 'counter3', value: 0),
    ];
    _shouldThrow = false;
  });
  testWidgets('initial build', (tester) async {
    await tester.pumpWidget(_App());
    //We expect to see three CounterItem widgets
    expect(find.byType(CounterItem), findsNWidgets(3));
    //
    expect(find.text('counter1: 0'), findsOneWidget);
    expect(find.text('counter2: 0'), findsOneWidget);
    expect(find.text('counter3: 0'), findsOneWidget);
    //
    //All counter widget are rebuilt one time (the initial rebuild)
    expect(numberOfRebuild['counter1'], 1);
    expect(numberOfRebuild['counter2'], 1);
    expect(numberOfRebuild['counter3'], 1);
  });

  testWidgets('increment counter1', (tester) async {
    await tester.pumpWidget(_App());

    await tester.tap(find.byKey(Key('counter1')));
    await tester.pump();

    //counter1 isWaiting
    expect(find.text('counter1: isWaiting'), findsOneWidget);
    expect(find.text('counter2: 0'), findsOneWidget);
    expect(find.text('counter3: 0'), findsOneWidget);
    //
    //injectedCounter isWaiting also
    expect(injectedCounter.isWaiting, isTrue);
    //
    //After one seconds
    await tester.pump(Duration(seconds: 1));
    //
    expect(find.text('counter1: 1'), findsOneWidget);
    expect(find.text('counter2: 0'), findsOneWidget);
    expect(find.text('counter3: 0'), findsOneWidget);
    //
    expect(injectedCounter.hasData, isTrue);
  });

  testWidgets('increment counter2', (tester) async {
    await tester.pumpWidget(_App());

    await tester.tap(find.byKey(Key('counter2')));
    await tester.pump();

    //counter2 isWaiting
    expect(find.text('counter1: 0'), findsOneWidget);
    expect(find.text('counter2: isWaiting'), findsOneWidget);
    expect(find.text('counter3: 0'), findsOneWidget);
    //
    //injectedCounter isWaiting also
    expect(injectedCounter.isWaiting, isTrue);
    //
    //After one seconds
    await tester.pump(Duration(seconds: 1));
    //
    expect(find.text('counter1: 0'), findsOneWidget);
    expect(find.text('counter2: 1'), findsOneWidget);
    expect(find.text('counter3: 0'), findsOneWidget);
    //
    expect(injectedCounter.hasData, isTrue);
  });

  testWidgets('increment counter3 with error', (tester) async {
    await tester.pumpWidget(_App());
    _shouldThrow = true;
    await tester.tap(find.byKey(Key('counter3')));
    await tester.pump();

    //counter3 hasError
    expect(find.text('counter1: 0'), findsOneWidget);
    expect(find.text('counter2: 0'), findsOneWidget);
    expect(find.text('counter3: isWaiting'), findsOneWidget);
    //
    //injectedCounter isWaiting also
    expect(injectedCounter.isWaiting, isTrue);
    //
    //After one seconds
    await tester.pump(Duration(seconds: 1));
    //
    expect(find.text('counter1: 0'), findsOneWidget);
    expect(find.text('counter2: 0'), findsOneWidget);
    expect(find.text('counter3: hasError'), findsOneWidget);
    //
    expect(injectedCounter.hasError, isTrue);
  });
}

```
Here you find the full operational test ([link](https://github.com/GIfatahTH/states_rebuilder/tree/master/states_rebuilder_package/test/injected_a_to_z/17-inherited_inject_async_test.dart))



To see more complete apps, link to: 
* [**countdown timer (Using global functional injection)**](https://github.com/GIfatahTH/states_rebuilder/tree/master/examples/004-2-countdown_timer_with_functional_injection)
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