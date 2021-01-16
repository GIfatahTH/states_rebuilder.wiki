## Mutable state management


to deal with mutable objects use:
- the `state` getter,
- the `setState` method to mutate the state, and
- Futures for the asynchronous methods.

```dart
class ProductStore {

  List<Product> products=[];

  Future<List<Product>> fetchProducts () async{
   return products = await repository.fetchProducts()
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
final productStore = RM.inject(
  ()=>ProductStore(),
  onSetState: On.error(
     (err) {
      //when add product fails, the product is removed and 
      //the UI is updated to display the old list
      //and this enError is executed
     },
    )
  );
```

> For mutable state management with global function injection head to [link](07-mutable_state_management)

* Fetching the product list,

```dart
productStore.futureBuilder<ProductStore>(
  future : (state, stateAsync)=> state.fetchProducts(),
  onWaiting : ()=> CircularProgressIndicator(),
  onError: (err)=> Text('Error'),
  onData: (products) {
    //As this widget is subscribed using futureBuilder,
    //whenever setState is called from any part of the widget tree this widget will rebuild.
    //...
  }
)
```
If we want to display a `SnackBar` if `fetchProducts` fails: 
```dart
productStore.futureBuilder<ProductStore>(
  future : (state, stateAsync)=> state.fetchProducts(),
  onSetState: On.error((err){
    //Show SnackBar
  })
  onWaiting : ()=> CircularProgressIndicator(),
  onError: (err)=> Text('Error'),
  onData: (products) {
    //As this widget is subscribed using futureBuilder,
    //whenever setState is called from any part of the widget tree this widget will rebuild.
    //...
  }
)
```

```dart

```
* displaying adding a product to the list:

```dart
productStore.listen(
  child: On(
    (){
      //display a list of products
    }
  )
)
//Or
productStore.rebuilder(
    (){
      //display a list of products
    }
)
```

```dart
RaiseButton(
  child: Text('add Product'),
  onPressed: (){
   productStore.setState((s)=>s.addProduct(product)),
   onSetState: On.data(
     (data){
      //When on product is added successfully ot the database this 
      //onData is executed
      //Navigate to another page is an example
    },
    )
  }
)
```
See in the example folder to see a working case for states_rebuilder with mutable store.
