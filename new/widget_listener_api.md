
## listen

```dart
Widget listen({
    required On<Widget> child, 
    On<void>? onSetState, 
    On<void>? onAfterBuild, 
    void Function()? initState, 
    void Function()? dispose, 
    bool Function(SnapState<T>?)? shouldRebuild, 
    Object? Function()? watch, 
    Key? key
  }
)
```

## child
The child the the part that will render in the widget tree. It is of type `On<Widget>`. On class has many named constructor that allows fro better control on when to rebuild the widget.
```dart
final model = RM.inject(()=> Model());

// in the widget tree.

//On() constructor: the widget is rebuild for each notification regardless the its state status
model.listen(
    child: On(()=> MyWidget());
)

//On.data() constructor: the widget is rebuild only if notification has `hasData` state status
model.listen(
    child: On.data(()=> MyWidget());
)

//On.waiting() constructor: the widget is rebuild only if notification has `isWaiting` or `hasData` state status
model.listen(
    child: On.data(()=> MyWidget());
)

//On.error() constructor: the widget is rebuild only if notification has `hasError` or `hasData` state status
model.listen(
    child: On.error(()=> MyWidget());
)

//On.all() constructor: for each state status there is a corresponding widget to render
model.listen(
    child: On.all(
        onIdle: ()=> Text('Idle'),
        onWaiting: ()=> Text('Waiting..'),
        onError: (error) => Text('Error'),
        onData: ()=> MyWidget(),
    );
)

//On.or() constructor: similar to On.all but state status callbacks 
// are optional with one required default one
model.listen(
    child: On.or(
        onWaiting: ()=> Text('Waiting..'),
        or: => MyWidget(),
    );
)
```