## Mutable state management


to deal with mutable objects use:
- the `state` getter,
- the `setState` method to mutate the state, and
- Futures for the asynchronous methods.

```dart
class ProductStore {

  List<Product> products=[];

  Future<void> fetchProducts () async{
    products = await repository.fetchProducts()
  }

  Future<void> addProduct(Product product)async{
    //add product to list, states_rebuilder will instantly refresh the UI to display the new list
    products.add(product);
    //call repository in the background
    await repository.addProduct(product).catchError((error){
      //on error remove the product. states_rebuilder will rebuild the UI to display the old list
      products.remove(product);
      //throw the error so states_rebuilder can handle it
      throw error;
    },
   )
  }
}
```
* Injecting the ProductStore

```dart
Injector(
  inject: [Inject(()=>ProductStore)],
  builder : (context){
    return MyHomePage();
  }
)
```

> For mutable state management with global function injection head to [link](07-mutable_state_management)

* Fetching the product list,
  - *for global ReactiveModel use:* 
```dart
WhenRebuilderOr<ProductStore>(
  observe : ()=> RM.get<ProductStore>()..setState((s) => s.fetchProducts()),
  onWaiting : ()=> CircularProgressIndicator(),
  builder: (context, productStoreRM) {
    //As this widget is subscribed to a global ReactiveModel,
    //whenever setState is called from any part of the widget tree this widget will rebuild.
    //...
  }
)
//or 
WhenRebuilderOr<ProductStore>(
  observe : ()=> RM.get<ProductStore>(),
  initState : (context,productStoreRM) => productStoreRM.setState((s)=>s.fetchProducts())
  onWaiting : ()=> CircularProgressIndicator(),
  builder: (context, productStoreRM) {
    //...
  }
)
```
If we want to display a `SnackBar` if `fetchProducts` fails: 
```dart
WhenRebuilderOr<ProductStore>(
  observe : ()=> RM.get<ProductStore>()
                  ..setState((s) => s.fetchProducts(), 
                   onError : (context, error){
                    //Show SnackBar or error dialog
                  }),
  onWaiting : ()=> CircularProgressIndicator(),
  builder: (context, productStoreRM) {
    //As this widget is subscribed to a global ReactiveModel,
    //whenever setState is called from any part of the widget tree this widget will rebuild.
    //...
  }
)
//or 
WhenRebuilderOr<ProductStore>(
  observe : ()=> RM.get<ProductStore>()..onError((context,error){
              //Show SnackBar or error dialog
            }),
  initState : (context,productStoreRM) => productStoreRM.setState((s)=>s.fetchProducts())
  onWaiting : ()=> CircularProgressIndicator(),
  builder: (context, productStoreRM) {
    //...
  }
)
```
In states_rebuild there are three level of error handling:

1- global such as this one : (This is considered the default error handler).
  ```dart
  RM.get<Foo>().onError((context,error){
    //...
  }),
  ```
2- semi-global : for `onError` defined in `setState` method. When defined it will override the gobble error handler.
  ```dart
  fooRM.setState((s)=>s.fooMethod(),
    onError: (context, error){
      // ...
    }
  )
  ```
3- local : for `onError` defined in the `StateBuilder` and `OnSetStateListener` widgets. Thy override the global and semi-global error for the widget where it is defined.
  ```dart
  OnSetStateListener(
    observe: ()=> RM.get<Foo>(),
    onError: (context ,error){
      //...
    },
    child://...
  )
  ```

  - *for local ReactiveModel use:* 

```dart
WhenRebuilderOr<ProductStore>(
  observe : ()=> RM.get<ProductStore>().future((state, stateAsync) {
    //future method returns a new reactiveModel it exposes the current state and a 
    // representation of the asynchronous state of ProductStore.

    state.fetchProducts();
  }),
  onWaiting : ()=> CircularProgressIndicator(),
  builder: (context, productStoreRM) {
    //As this widget is subscribed to a ReactiveModel created here,
    //this widget is independent and will rebuild only in respond to the future of fetchProducts
    //This is the preferred choice here because fetchProducts should be called only once the app start.
  }
)
//OR
WhenRebuilderOr<ProductStore>(
  observe : ()=> RM.get<ProductStore>().asNew('MySeed')..setState((s) => s.fetchProducts()),
  onWaiting : ()=> CircularProgressIndicator(),
  builder: (context, productStoreRM) {
    //RM.get<ProductStore>().asNew('MySeed') creates a new ReactiveModel that decorates the same ProductStore
    //see later for more details
    //...
  }
)
//OR with error
WhenRebuilderOr<ProductStore>(
  observe : ()=> RM.future(Injector.get<ProductStore>().fetchProducts())
              ..onError(context,error){
                //...
              },
  onWaiting : ()=> CircularProgressIndicator(),
  builder: (context, productStoreRM) {
    //...
  }
)
```
* displaying adding a product to the list:

```dart
StateBuilder<ProductStore>(
  observe : ()=> RM.get<ProductStore>(),
  builder : (context , productStoreRM){
    //display a list of products
  }
)
```

```dart
RaiseButton(
  child: Text('add Product'),
  onPressed: (){
    RM.get<ProductStore>().setState((s)=>s.addProduct(product)),
    onData: (context,data){
      //When on product is added successfully ot the database this 
      //onData is executed
    },
    onError: (context, error){
      //when add product fails, the product is removed and 
      //the UI is updated to display the old list
      //and this enError is executed
    }
  }
)
```
See in the example folder to see a working case for states_rebuilder with mutable store.
