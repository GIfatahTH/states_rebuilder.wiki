
Regarding performance : 

## Cleaning resources
* Injected models are instantiated lazily, that is, they do not occupy memory until they are used for the first time.
* Injected models are wiped out, cleaned, and deleted from memory by default when they are no longer in use.
    > The injected model can have many observers throughout its life cycle. The injected model retains its state as long as it has observers. When the last observer is removed, the injected model is dispsed. The last observer can be a widget or another injected model (as in the computed injected model).
* To keep the state of an injected model, you can set the `autoDisposeWhenNotUsed` parameter to false. In this case, the model must be disposed of manually.
* The injected models which are used but never listened to (rare cases), are not automatically deleted. They must be disposed manually.
* To manually dispose an injected model, you can call its `Disposed` method or use the static` RM.disposeAll ()` method in a dispose method of a StatefulWidget.
* If the injected model has a pending future or an open stream, it will be automatically closed to avoid memory leaks.
* The injected models come with the `onInitialized` and` onDisposed` methods which replace the `initState` and` dispose` methods of the StatefulWidget

Here is an example: of an injected stream.

```dart

//used for Test,
//It holds the stream emitted data.
int streamData;

final injectedStream = RM.injectStream(
  () => Stream<int>.periodic(
    Duration(seconds: 1),
    (data) {
      streamData = data;
      return data;
    },
  ),
);

//Use StatefulWidget
class MyApp extends StatefulWidget {
  @override
  _MyAppState createState() => _MyAppState();
}

class _MyAppState extends State<MyApp> {
  //variable used to hide the injected stream widget observer
  bool _isHidden = false;
  @override
  Widget build(BuildContext context) {
    return Directionality(
      textDirection: TextDirection.rtl,
      child: Column(
        children: [
          if (!_isHidden)
            injectedStream.rebuilder(
              () => Text('${injectedStream.state}'),
            )
          else
            Text('Injected stream is disposed'),
          RaisedButton(
            child: Text('Toggle Hide'),
            onPressed: () => setState(() => _isHidden = !_isHidden),
          ),
        ],
      ),
    );
  }
}

void main() {
  testWidgets(
    'Should close stream when injected model is disposed',
    (tester) async {
      await tester.pumpWidget(MyApp());
      //Initial value of stream is null
      expect(find.text('null'), findsOneWidget);
      expect(streamData, isNull);

      //after 1 second emitting 0
      await tester.pump(Duration(seconds: 1));
      expect(find.text('0'), findsOneWidget);
      expect(streamData, 0);

      //after another 1 second emitting 1
      await tester.pump(Duration(seconds: 1));
      expect(find.text('1'), findsOneWidget);
      expect(streamData, 1);

      //hide injected stream widget observer
      await tester.tap(find.byType(RaisedButton));
      await tester.pump();
      //
      expect(find.text('Injected stream is disposed'), findsOneWidget);
      //the stream does not emit any new value
      expect(streamData, 1);

      //after 1 second, the stream does not emit any new value
      await tester.pump(Duration(seconds: 1));
      expect(streamData, 1);

      //after another 1 second, the stream does not emit any new value
      await tester.pump(Duration(seconds: 1));
      expect(streamData, 1);

      //which means that the stream is disposed

      //If we toggle to display the injected stream,
      //an new stream subscription is established and we expect to see the value
      // null, 0, 1, and so on.
    },
  );
}
```
Here you find the full operational test ([link](https://github.com/GIfatahTH/states_rebuilder/tree/master/states_rebuilder_package/test/injected_a_to_z/19-performance1_test.dart))

## Limiting the rebuild
* With the injected models, you can easily control which part of the widget tree to rebuild and when.
    > - user rebuilder if you want to rebuild only when the state has data.
    > - Use `whenRebuilderOr` if you want to optionally rebuild on other passible state change
    > - Use `whenRebuilder` if you want to exhaustively handle all possible state changes
* Avoid unnecessary rebuild by preventing rebuild if state is not changed even after calling `setState`.

## Preserving the state
* One particularity of injected model is that they can be defined for example inside the builder of a widget and they keep there state even after the build method is called.

Look at this example:

```dart
class ParentWidget extends StatefulWidget {
  @override
  Widget build(BuildContext context) {
    //Injected model defined inside the build method
    final counter = RM.inject(()=>0); //can be any type of injection
    return counter.rebuilder(
          ()=> Text(counter.state)
        );
  }
}
```
That's the good news, If the `ParentWidget` rebuilds for any reason, the counter state is preserved.

Let's see this example:

Let's imagine we obtained a list of items form backend service, we want to display it, and after change each item in individually without rebuilding the whole list.

```dart
//Create a reactiveModel.
//Its sole purpose is the rebuild the whole list.
final model = RM.create('');
//variable to count the number of whole list rebuild
//Use in Tests
int numberOfWHoleListRebuild = 0;

final counters = [0, 10, 100, 1000];//can be fetched from a backend service

class Counters extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    //Use StateBuilder to register to model
    return StateBuilder(
        observe: () => model,
        builder: (_, __) {
          //onEach rebuild increment numberOfWHoleListRebuild
          numberOfWHoleListRebuild++;
          return Directionality(
            textDirection: TextDirection.ltr,
            //The listView builder
            child: ListView.builder(
              itemCount: counters.length,
              itemBuilder: (ctx, index) {
                return CounterItem(index: index);
              },
            ),
          );
        });
  }
}

class CounterItem extends StatelessWidget {
  final int index;
  //create an Injected model for each item.
  final Injected<int> counter;

  CounterItem({Key key, this.index})
      //This will be called whenever any of the parent widget rebuilds.
      : counter = RM.inject(() => counters[index]),
        super(key: key);

  @override
  Widget build(BuildContext context) {
    return Row(
      children: [
        RaisedButton(
          //Key use in tests
          key: Key('button-$index'),
          child: counter.rebuilder(
            () => Text('${counter.state}'),
          ),
          onPressed: () => counter.state++,
        )
      ],
    );
  }
}

void main() {
  setUp(() {
    //reset to zero before each test
    numberOfWHoleListRebuild = 0;
  });
  testWidgets('Initial build', (tester) async {
    await tester.pumpWidget(Counters());
    //Expect to see 4 RaisedButtons
    expect(find.byType(RaisedButton), findsNWidgets(4));
    //Here is the details:
    expect(find.text('0'), findsOneWidget);
    expect(find.text('10'), findsOneWidget);
    expect(find.text('100'), findsOneWidget);
    expect(find.text('1000'), findsOneWidget);
    //
    //The first build
    expect(numberOfWHoleListRebuild, equals(1));
  });

  testWidgets('Should increment counter of index 1', (tester) async {
    await tester.pumpWidget(Counters());

    //Tap on the button that has '10' as text
    await tester.tap(find.byKey(Key('button-1')));
    await tester.pump();

    expect(find.text('0'), findsOneWidget);
    expect(find.text('11'), findsOneWidget); //the changes
    expect(find.text('100'), findsOneWidget);
    expect(find.text('1000'), findsOneWidget);
  });

  testWidgets(
      'Should increment counter of index 2 and preserve state after parent rebuild',
      (tester) async {
    await tester.pumpWidget(Counters());

    //Tap on the button that has '100' as text
    await tester.tap(find.byKey(Key('button-2')));
    await tester.pump();
    expect(find.text('0'), findsOneWidget);
    expect(find.text('10'), findsOneWidget);
    expect(find.text('101'), findsOneWidget); //Here the change
    expect(find.text('1000'), findsOneWidget);
    //
    expect(numberOfWHoleListRebuild, equals(1));

    //Rebuild the whole list
    model.notify();
    await tester.pump();

    //Indeed the whole list is rebuilt
    expect(numberOfWHoleListRebuild, equals(2));

    //The state is preserved
    expect(find.text('0'), findsOneWidget);
    expect(find.text('10'), findsOneWidget);
    expect(find.text('101'), findsOneWidget);
    expect(find.text('1000'), findsOneWidget);

    //Tap on the button that has '1000' as text
    await tester.tap(find.byKey(Key('button-3')));
    await tester.pump();
    expect(find.text('0'), findsOneWidget);
    expect(find.text('10'), findsOneWidget);
    expect(find.text('101'), findsOneWidget);
    expect(find.text('1001'), findsOneWidget);
  });
}
```


Here you find the full operational test ([link](https://github.com/GIfatahTH/states_rebuilder/tree/master/states_rebuilder_package/test/injected_a_to_z/19-performance1_test.dart))



## Tutorial content:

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