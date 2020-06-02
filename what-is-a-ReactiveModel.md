## What is a `ReactiveModel`
* It is an abstract class.
* In the framework of the observer pattern (or observable-observer couple), ReactiveModel is the observable part. Observer widgets can subscribe to it to be notified to the rebuild.
* It exposes the `state` getter and setter to mutate the state and notify observers.
* It offers `setState` method to perform more elaborate state mutation (futures and streams).
* It exposes four getters to track its state, (`isIdle`,` isWaiting`, `hasError`, and` hasData`).
* And much more ...


In `states_rebuilder`, you write your business logic part with pure dart classes, without worrying about how the UI will interact with it and when to get the notification.
`states_rebuilder` decorate your plain old dart class with a `ReactiveModel` model using the decorator pattern.

> **Intent of decorator pattern**    
> Adds new behaviors to objects by placing these objects inside special wrapper objects that contain the behaviors.

`ReactiveModel` decorates your plain old dart class with the following behaviors: 

The getters are : 
* **state**: returns the registered raw singleton of the model.
* **stateAsync** return the state as future.
* **connectionState** : It is of type `ConnectionState` (a Flutter defined enumeration). It takes three values:  
      1- `ConnectionState.none`: Before executing any method of the model.  
      2- `ConnectionState.waiting`: While waiting for the end of an asynchronous task.   
      3- `ConnectionState.done`: After running a synchronous method or the end of a pending asynchronous task.  
* **isIdle** : It's of bool type. It is true if `connectionState` is `ConnectionState.none`
* **isWaiting**: It's of bool type. It is true if `connectionState` is `ConnectionState.waiting`
* **hasError**: It's of bool type. It is true if the asynchronous task ends with an error.
* **error**: Is of type dynamic. It holds the thrown error.
* **hasData**: It is of type bool. It is true if the connectionState is done without any error.

The fields are:
* **joinSingletonToNewData** : It is of type dynamic. It holds data sent from a new reactive instance to the reactive singleton.
* **subscription** : it is of type `StreamSubscription<T>`. It is not null if you inject streams using `Inject.stream` constructor. It is used to control the injected stream.   

The methods are:
* **setState**: return a `Future<void>`. It is used to mutate the state and notify listeners after state mutation. 
   * setState works well with immutable and immutable state.
   * setState automatically handle async calls (futures or streams) indistinguishably.
   * setState offers a clean interface to handle side effects.
* **future**: return a `ReactiveModel<T>`. It awaits for a future from the state, create a new `ReactiveModel` mode, notify observer with the ConnectionState status.
* **stream** return a `ReactiveModel<T>`. It listens to a stream from the state, create a new ReactiveModel model, subscribe to the stream and notify observers on data emitting.
* **whenConnectionState** Exhaustively switch over all the possible statuses of [connectionState]. Used mostly to return [Widget]s. It has four required parameters (`onIdle`, `onWaiting`, `onData` and `onError`).
* **restToIdle** used to reset the async connection state to `isIdle`.
* **restToHasData** used to reset the async connection state to `hasData`.
* **onError** a global error handler callback.
* **onData** a global on data handler callback.
* **listenToRM** A callBack that exposed the `ReactiveModel` instance. It is used to listen to the `ReactiveModel` outside the widget tree.
* **notify** : Notify observers to rebuild without changing the state.
* **refresh** : recall the creation function.  
