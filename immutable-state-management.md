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
Injector(
  inject: [Inject(()=>ProductState)],
  builder : (context){
    return MyHomePage();
  }
)
```

> For immutable state management with global function injection head to [link](08-immutable_state_management)


* Fetching the product list,
- for global ReactiveModel use: 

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
  observe : ()=> RM.get<ProductState>(),
  initState : (context,productStateRM) => productStateRM.setState((s)=>s.fetchProducts())
  onWaiting : ()=> CircularProgressIndicator(),
  builder: (context, productStoreRM) {
    //...
  }
)
```
* displaying adding a product to the list:
```dart
StateBuilder<ProductStore>(
  observe : ()=> RM.get<ProductState>(),
  builder : (context , productStoreRM){
    //display a list of products
  }
)
```

```dart
RaiseButton(
  child: Text('add Product'),
  onPressed: (){
    RM.get<ProductStore>().setState((s)=>s.addProduct(product),
    onError: (context, error){
      //when add product fails, the product is removed and 
      //the UI is updated to display the old list
      //and this enError is executed
    }
  }
)
```
See in the example folder to see a working case for states_rebuilder with immutable state.

For more details on the immutable state management [see here](changelog/v-1.15.0.md)
