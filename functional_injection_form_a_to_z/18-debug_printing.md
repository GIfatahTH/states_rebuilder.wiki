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