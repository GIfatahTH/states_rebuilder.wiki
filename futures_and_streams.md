In states_rebuilder, the user interface and business logic live in two separate worlds to the point that you can change the return type of any methods without affecting the user interface.

Let's see how with this example

Here is the logic: 

```dart
class MyLogic {

    int someMethod(){
        // First simple synchronous implementation
    }
}
```
In the UI world, we can simply invoke the method with `setState`.

```dart
Widget builder(BuildContext context){
    *
    *
    *
    onPressed(){
        //call someMethod() and notify listeners
        myLogic.setState((s)=>s.someMethod())
    }
}
```

Now  in the future you might want `someMethod` to fetch data from a database or any backend service. `someMethod` signature needs to change to return `Future<int>`:

```dart
class MyLogic {

    Future<int> someMethod(){
        //  fetch something
    }
}
```
Although the return type of the method is changed, states_rebuilder, handles the new type without changing anything in the user interface.

You want to return a stream, no problem without affecting the UI.

```dart
class MyLogic {

    Future<int> someMethod(){
        // First simple synchronous implementation
    }
}
```

