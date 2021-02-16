states_rebuilder offers a build-in and simple debug logger.

Let's see the output of a simple counter app:

```dart
middleSnapState: (middleSnap) {
    middleSnap.print(); //Build-in logger
},
```
this will be the output:(From state initializing to state disposing)
```
<int> : INITIALIZING... ==> isIdle : 0
<int> : isIdle : 0 ==> hasData: 1
<int> : hasData: 1 ==> hasData: 2
<int> : hasData: 2 ==> DISPOSING...
```

Notice `<int>`. It is the type of the injected state.

You can give the injected state a name to distinguish it in the log console:

```dart
middleSnapState: (middleSnap) {
    middleSnap.print(
        preMessage: 'counter',
    ); //Build-in logger
},
```
this will be the output:
```
<counter> : INITIALIZING... ==> isIdle : 0
<counter> : isIdle : 0 ==> hasData: 1
<counter> : hasData: 1 ==> hasData: 2
<counter> : hasData: 2 ==> DISPOSING...
```
You can also define who the state is printed. This is useful if the state is for example a long list of items, you can only print the length of the list.


```dart
middleSnapState: (middleSnap) {
    middleSnap.print(
        stateToString,: (state) => 'Length :${state.length}',
    ); //Build-in logger
},
```
this is output:
```
<counter> : INITIALIZING... ==> isIdle : Length :0
<counter> : isIdle : Length :0 ==> hasData: Length :36
<counter> : hasData: Length :36 ==> hasData: Length :97
<counter> : hasData: Length :97 ==> DISPOSING...
```