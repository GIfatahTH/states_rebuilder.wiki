In Flutter, almost all side effects need an active `BuildContext`.
* To navigate between screens, you need a `BuildContext` to get the `NavigatorState`.
* To display the dialog boxes, you need a `BuildContext`.
* To show a snackBar, you need a `BuildContext` to get the active `ScaffoldState`.
* ThemeDate, MediaQuery, DatePicker, and many others require the availability of `BuildContext`.

Although it is a very important concept, the availability of `BuildContext` is limited within the `build` method or the state class of a `StatefulWidget`.

`states_rebuilder` manages to always expose an alive BuildContext` and makes it available everywhere, even outside the widget tree.

To get the  active alive `BuildContext` :
```dart
RM.context; 
```
The `BuildContext` exposed by` states_rebuilder` is active in the sense that it continues to update to contain the value of the last added widget specific to` states_rebuilder` (`Injector`,` StateBuilder`, `WhenRebuilder`,` WhenRebuilderOr`).

That said:
* You must define at least one widget of `states_rebuilder` (must be a child of MaterialApp). This is quite obvious because at the end you use `states_rebuilder` to manage the state and you will certainly define a bunch of them.
* The `BuildContext` is an active leaf of the widget tree, so we are 100% sure of getting valid` NavigatorState` and `ScaffoldState` (this is very important. See below).

## Navigation
to get the `NavigatorState` :
```dart
RM.navigator; 

//ex:
onPressed : (){
   RM.navigator.pushNamed('/route');
}
```
## Show dialogs
use the static method `RM.show`:
```dart
RM.show((BuildContext context ){
    //It exposed the active build context
    showDialog(
      context: context,
      builder: (context) {
      return AlertDialog( ... )
    }
}); 
```
## Theme and MediaQuery
to get the `ThemeData` and `MediaQueryData` :
```dart
RM.theme; 
RM.mediaQuery; 
```
## ScaffoldState
To get the `ScaffoldState` : 
```dart
RM.scaffold; 

//ex:
onPressed : (){
   RM.scaffold.showBottomSheet(...const);
   RM.scaffold.openDrawer();
   RM.scaffold.showSnackBar(..);
}
```
To understand what Active `BuildContext` means and how beneficial it is, Let's imagine this scenario.

* Let's say we have two screens. 
* Let's navigate from screen one to screen two;
* Let's call an asyn method and set it to display a SnackBar when completes.
* Let's pop to the first screen before the asyn method completes.
* The time the asyn method completes, an error saying that 'Looking up a deactivated widget's ancestor is unsafe' will be thrown.

This type of error is common when we register a callback that uses a `BuildContext` of a widget that is removed from the widget tree the time the callback is invoked.

With the concept of active "BuildContext" used in "states_rebuilder", when we pop to the first page, the exposed "BuildContext" updates hold the `BuildContext` of the first page, and when the asyn method completes, a `SnackBar` will be displayed from the `Scaffold` of the first page.

by using the active `BuildContext` of `states_rebuilder` you are sure to never see an error saying "Looking up a deactivated widget's ancestor is unsafe".

This is a working demo example of what has been said

```dart

//From outside the widget tree.
void showAlertDialog() {
  RM.show(
    (context) {
      //show method exposed the active BuildContext,
      showDialog(
        context: context,
        builder: (context) {
          return AlertDialog(
            actions: [
              RaisedButton(
                onPressed: () {
                  //Navigation without context
                  RM.navigator.pop();
                  RM.navigator.push(
                    MaterialPageRoute(
                      builder: (c) => Page2(),
                    ),
                  );
                },
                child: Text('Alert Dialog'),
              )
            ],
          );
        },
      );
    },
  );
}

void showSnackBar() async {
  await Future.delayed(Duration(seconds: 3));
  RM.scaffoldState.showSnackBar(SnackBar(content: Text('Hi')));
}

void main() {
  runApp(
    MaterialApp(home: Page1()),
  );
}

class Page1 extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: Center(
        child: StateBuilder(
          observe: () => RM.create(true),
          builder: (_, __) {
            return RaisedButton(
              child: Text('go to page 1'),
              onPressed: showAlertDialog,
            );
          },
        ),
      ),
    );
  }
}

class Page2 extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: Center(
        child: StateBuilder(
          observe: () => RM.create(0),
          builder: (_, __) => Column(
            children: [
              RaisedButton(
                child: Text('show SnackBar'),
                onPressed: showSnackBar,
              ),
              RaisedButton(
                child: Text('pop'),
                onPressed: () {
                  RM.navigator.pop();
                },
              ),
            ],
          ),
        ),
      ),
    );
  }
}
```
