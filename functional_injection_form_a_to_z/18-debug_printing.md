Printing useful information into the console is a programmer's most repetitive task.

In `states_rebuilder` and with global functional injection there is the parameter `debugPrintWhenNotifiedPreMessage` which gives you everything you need

Let's take the example of the simple counter app and run the first test.

```dart
final Injected<int> counter = RM.inject<int>(
  () => 0,
  //We use empty string to enable debugging
  debugPrintWhenNotifiedPreMessage: '',
);
```
Here what we see in the debug console:

```
[states_rebuilder] : (initialized) RM<int>-[isIdle] | Observers(0 widgets, 0 models) | (#C 654829282) | state: (0)
[states_rebuilder] : RM<int>-[hasData] | Observers(1 widgets, 0 models) | (#C 654829282) | state: (1)
[states_rebuilder] : (disposed) RM<int>-[hasData] | Observers(0 widgets, 0 models) | (#C 654829282) | state: (1)
```

Explanation :
```
[states_rebuilder] : (initialized) RM<int>-[isIdle] | Observers(0 widgets, 0 models) | (#C 654829282) | state: (0)
                           ^          ^       ^                      ^                        ^              ^       
                           |          |       |                      |                        |              |
    The state is first created (1)    |       |                      |                        |              | 
                                      |       |                      |                        |              |
                                      |       |                      |                        |              |
              ReactiveModel of type int (2)   |                      |                        |              |
                                              |                      |                        |              |
                                              |                      |                        |              |
                        The status of the state (3)                  |                        |              |
                                                                     |                        |              |
                                                                     |                        |              |
                                                    Number of observers                       |              |
                                                                                              |              |
                                                                                              |              |
                                                                                   The hashCode              |
                                                                                                             |
                                                                                        the current state (as defined in toSting)
```
 * (1) : If the state is disposed we see `(disposed)` as in line 3 of console. When the state is notified we see nothing.
 * (2) : Other values: 
    - `RM<MyModel>` if the injected model of type MyModel
    -` Future<RM<int>>` if the injected model is future
    - `Stream<RM<int>>` if the injected model is stream
    - `computed RM<int>` if the injected model is computed.
 * (3) : Other values: 
    - `isWaiting` when the model is waiting
    - `hasData` when the model has data
    - `hasError` when the model has error (the error message will be displayed instead of the current state)


To distinguish between the many `RM<int>` that we have, we can use a custom name of our choice:

```dart
final Injected<int> counter = RM.inject<int>(
  () => 0,
  //Name it counter1
  debugPrintWhenNotifiedPreMessage: 'counter1',
);
```

Here is what we see in the debug console: "counter1" is added to the start of the console message.

```
[states_rebuilder] counter1: (initialized) RM<int>-[isIdle] | Observers(0 widgets, 0 models) | (#C 654829282) | state: (0)
[states_rebuilder] counter1: RM<int>-[hasData] | Observers(1 widgets, 0 models) | (#C 654829282) | state: (1)
[states_rebuilder] counter1: (disposed) RM<int>-[hasData] | Observers(0 widgets, 0 models) | (#C 654829282) | state: (1)
```