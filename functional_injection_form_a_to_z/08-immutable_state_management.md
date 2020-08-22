
## The store

Let's use the immutable counter state.
```dart
bool shouldThrow = false;

@immutable
class CounterState {
  //methods can not mutate the value of the counter field
  //they return a new counterState instance
  final int counter;

  CounterState(this.counter);
   //Note that methods are pure functions

   
  //1- Synchronous mutation
  CounterState incrementSync() {
    if (shouldThrow) {
      throw Exception('ERROR 😠');
    }
    return CounterState(counter + 1);
  }

  //2- Async mutation Future
  Future<CounterState> futureIncrement() async {
    //Pessimistic 😢: wait until future completes without error to increment
    await Future.delayed(Duration(seconds: 1));
    if (shouldThrow) {
      throw Exception('ERROR 😠');
    }
    return CounterState(counter + 1);
  }

  //3- Async Stream
  Stream<CounterState> streamIncrement() async* {
    //Optimistic 😄: start incrementing and if the future completes with error
    //go back the the initial state
    yield CounterState(counter + 1);

    await Future.delayed(Duration(seconds: 1));
    if (shouldThrow) {
      yield this;
      throw Exception('ERROR 😠');
    }
  }
}

```

## Injection

```dart
final counter = RM.inject(() => CounterState(0));
```

Compared to [mutable state management](07-mutable_state_management.md), we just changed the counterStore to be immutable.
The rest of the code is exactly the same as for the mutable state.

This means that with `states_rebuilder` you can handle mutable or immutable state which is important you can refactor from mutable to immutable and vice versa without affecting the UI part.


Here you find the full operational test ([link](https://github.com/GIfatahTH/states_rebuilder/states_rebuilder_package/test/injected_a_to_z/08-immutable_state_managemnt_test.dart))

To see more complete apps, link to: 
* [**User posts and comments (Using global functional injection)**](https://github.com/GIfatahTH/states_rebuilder/examples/007-2-clean_architecture_dane_mackier_app_with_functional_injection)
* [**Todo MVC with immutable state and firebase cloud service (Using global functional injection)**](https://github.com/GIfatahTH/states_rebuilder/examples/009-1-2-clean_architecture_todo_mvc_cloud_firestore_immutable_state_with_functional_injection)
* [**Todo MVC with mutable state and sharedPreferences for persistence (Using global functional injection)**](https://github.com/GIfatahTH/states_rebuilder/examples/009-2-2-clean_architecture_todo_mvc_mutable_state-with__functional_injection)
* [**Todo MVC following flutter_bloc library approach (Using global functional injection)**](https://github.com/GIfatahTH/states_rebuilder/examples/09-3-2-todo_mvc_the_flutter_bloc_way_with__functional_injection)


## Tutorial contents :

1. [Simple counter app](01-simple_counter.md)
2. [Simple counter app with random error](02-simple_counter_with_random_error..md)
3. [Computed counter](03-computed_counter.md)
4. [The `isWaiting` and `hasError` state of a computed counter](04-computed_counter_awaiting_and_error_state.md)
5. [Authentication and fetching products example](05-authentication_and_fetch_products.md)
6. [User auto log in example](06-user_auto_log_in.md)
7. [Mutable state management](07-mutable_state_management.md)
8. [Immutable state management](08-immutable_state_management.md)
9. [Flavors and Development environments](09_flavor.md)
10. [Undo / redo a state](10-undo_redo_state.md)
11. [Side effects without BuildContext](11-side_effects_without_buildContext.md)
12. [Timer example](12.timer.md)
13. [countdown timer example](13-count_down_timer.md)
14. [Search app](14-search_app.md)
15. [Exceptions](15-exceptions.md)