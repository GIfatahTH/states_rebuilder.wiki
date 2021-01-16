## Immutable state management
```dart
@immutable
class ProductState {

 final List<Product> products;

 ProductState(this.products);

  //As we want to display a CircularProgressIndicator while waiting
  //we just use Future and await for it.
  Future<ProductState> fetchProducts () async{
    final results = await repository.fetchProducts()
    return ProductState(results);
  }

  Stream<ProductState> addProduct(Product product) async*{
    //yield the new ProductState, states_rebuilder will instantly refresh the UI to display the new list
    yield ProductState([...products, product]);
    try {
    //call repository in the background
      await repository.addProduct(product);
    }catch (e){
      //yield the old state. states_rebuilder will rebuild the UI to display the old list
      yield this;
      //throw the error so states_rebuilder can handle it
      throw error;
    }
  }
}
```
* Injecting the ProductState

```dart
final productState = RM.inject(()=> ProductState())
```

> For immutable state management with global function injection head to [link](08-immutable_state_management)


* Fetching the product list,


```dart
productState.futureBuilder<ProductState>(
  future : (state, stateAsync)=> state.fetchProducts(),
  onWaiting : ()=> CircularProgressIndicator(),
  onError: (err)=> Text('Error'),
  onData: (productState) {
    //As this widget is subscribed using futureBuilder,
    //whenever setState is called from any part of the widget tree this widget will rebuild.
    //...
  }
)

If we want to display a `SnackBar` if `fetchProducts` fails: 
```dart
productState.futureBuilder<ProductState>(
  future : (state, stateAsync)=> state.fetchProducts(),
  onSetState: On.error((err){
    //Show SnackBar
  })
  onWaiting : ()=> CircularProgressIndicator(),
  onError: (err)=> Text('Error'),
productState    //As this widget is subscribed using futureBuilder,
    //whenever setState is called from any part of the widget tree this widget will rebuild.
    //...
  }
)
```
* displaying adding a product to the list:
```dart
productState.listen(
  child: On(
    (){
      //display a list of products
    }
  )
)
//Or
productState.rebuilder(
    (){
      //display a list of products
    }
)
```

```dart
RaiseButton(
  child: Text('add Product'),
  onPressed: (){
    productState.setState((s)=>s.addProduct(product),
    onSetState: On.error((err){
      //when add product fails, the product is removed and 
      //the UI is updated to display the old list
      //and this enError is executed
     }
    )
  }
)
```
See in the example folder to see a working case for states_rebuilder with immutable state.
