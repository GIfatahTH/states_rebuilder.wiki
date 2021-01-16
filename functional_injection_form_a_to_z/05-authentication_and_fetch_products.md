This is a real scenario, where we want to authenticate and log in a user and fetch products related to the logged user.

## models
Let use these simple model for user and product:

```dart
//Simple user model
class User {
  final String userId;
  final String token;

  User({this.userId, this.token});
}

//Simple product model
class Product {
  final String id;

  Product({this.id});
}
```

## Repository:
This interfaces of our repositories: 
```dart
abstract class IAuthRepository {
  Future<User> login(String name, String email);
  Future<void> logout();
}

//The product Repository depends on the authenticate user
abstract class IProductRepository {
  final String userId;
  final String token;

  IProductRepository(this.userId, this.token);

  //get products related to the authenticated user
  Future<List<Product>> getProducts();
}
```
## Implementation of the repositories (data_source):
```dart
//Maybe firebase or any other service
class FirebaseAuth implements IAuthRepository {
  @override
  Future<User> login(String name, String password) {
    //Some implementation
    throw UnimplementedError();
  }

  @override
  Future<void> logout() {
    //Some implementation
    throw UnimplementedError();
  }
}

class FirebaseCloud implements IProductRepository {
  final String token;
  final String userId;
  FirebaseCloud({this.token, this.userId});
  @override
  Future<List<Product>> getProducts() {
    //depending on the userID and on the token the corresponding products will be returned
    throw UnimplementedError();
  }
}
```

## business logic (Service)
service classes are the link between UI and implementation of repositories (data_sources).
```dart
class AuthService {
  final IAuthRepository _authRepository;

  AuthService(this._authRepository);
  User user;
  Future<User> login({String name, String password}) async {
    user = await _authRepository.login(name, password);
    return user;
  }

  void logout() {
    user = null;
    _authRepository.logout();
  }
}

class ProductService {
  final IProductRepository _productRepository;

  ProductService(this._productRepository);
  List<Product> products;
  Future<List<Product>> getProducts() async {
    products = await _productRepository.getProducts();
    return products;
  }
}
```

## Injection

```dart
//Inject the FirebaseAuth and register it with IAuthRepository (It will be mocked)
final authRepository = RM.inject<IAuthRepository>(() => FirebaseAuth());
//Inject the authService
final authService = RM.inject(() => AuthService(authRepository.state));
//
//Inject the FirebaseCloud and register it with IProductRepository (It will be mocked)
//As it depends on the authService, we use  injectComputed
final productRepository = RM.injectComputed<IProductRepository>(
  compute: (_) => FirebaseCloud(
    userId: authService.state.user?.userId,
    token: authService.state.user?.token,
  ),
  //re-execute the compute method only if the user changes
  shouldCompute: (IProductRepository oldState) =>
      oldState?.userId != authService.state.user?.userId,
);

//Inject Product Service
final productService = RM.inject(() => ProductService(productRepository.state));
```

## The UI

```dart
class MyApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    // listen to authService
    return authService.whenRebuilderOr(
      onWaiting: () => Text('Waiting for authentication'),
      builder: () =>
          authService.state.user == null ? AuthPage() : ProductPage(),
    );
  }
}

class AuthPage extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Text('Auth Page');
  }
}

class ProductPage extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return productService.whenRebuilder(
      //fetch for products once the ProductPage is initialized
      initState: () => productService.setState((s) => s.getProducts()),
      onIdle: () => Text('onIdle'),
      onWaiting: () => Text('Waiting for products'),
      onError: (e) => Text('error : $e'),
      onData: () => Column(
        children: productService.state.products.map((p) => Text(p.id)).toList(),
      ),
    );
  }
}
```

## Testing

Mocking the  repositories

```dart
class FakeAuthRepository extends IAuthRepository {
  @override
  Future<User> login(String name, String email) async {
    //
    await Future.delayed(Duration(seconds: 1));
    //Simulate two user can log in
    if (name == 'user-1') {
      return User(userId: 'user-1', token: 'token-1');
    }
    if (name == 'user-2') {
      return User(userId: 'user-2', token: 'token-2');
    }
    return null;
  }

  @override
  Future<void> logout() async {
    //logout
  }
}
```

```dart
class FakeProductRepository extends IProductRepository {
  
  FakeProductRepository({String userId, String token}) : super(userId, token);

  @override
  Future<List<Product>> getProducts() async {
    //
    await Future.delayed(Duration(seconds: 1));
    //Depending on logged user: 
    if (userId == 'user-1') {
      //return one product for user-1
      return [Product(id: 'Product-1-user-1')];
    }
    if (userId == 'user-2') {
      //return two products for user-2
      return [Product(id: 'Product-1-user-2'), Product(id: 'Product-2-user-2')];
    }
    return null;
  }
}
```

```dart
void main() {
  //inject the fake implementations
  authRepository.injectMock(() => FakeAuthRepository());
  //Fake the computed injection
  productRepository.injectComputedMock(
    compute: (_) => FakeProductRepository(
      userId: authService.state.user?.userId,
      token: authService.state.user?.token,
    ),
  );
  //
  testWidgets('first start, app in the Auth page', (tester) async {
    await tester.pumpWidget(MaterialApp(
      home: MyApp(),
    ));
    //at start up we expect to see the AuthPage
    expect(find.byType(AuthPage), findsOneWidget);
  });

  //
  testWidgets('user filled fields and logged in', (tester) async {
    await tester.pumpWidget(MaterialApp(
      home: MyApp(),
    ));

    //simulate use entered a name and an password
    //for user-1
    void _onPressedLogInUser1() {
      authService.setState(
        (s) => s.login(name: 'user-1', password: 'user1@mail.com'),
      );
    }
    //for user-2
    void _onPressedLogInUser2() {
      authService.setState(
        (s) => s.login(name: 'user-2', password: 'user2@mail.com'),
      );
    }

    //simulate user tapped the logout button
    void _onPressedLogout() {
      authService.setState(
        (s) => s.logout(),
      );
    }

    //First scenario: log in with user-1
    //
    //User tapped on the log in button
    _onPressedLogInUser1();

    await tester.pump();
    //Waiting for authentication
    expect(find.text('Waiting for authentication'), findsOneWidget);
    //after 1 second
    await tester.pump(Duration(seconds: 1));
    //we are int ProductPage screen
    expect(find.byType(ProductPage), findsOneWidget);
    await tester.pump();
    //the fetch for products in triggered and we are waiting for them
    expect(find.text('Waiting for products'), findsOneWidget);
    //after one second
    await tester.pump(Duration(seconds: 1));
    //Whe get one product of user-1
    expect(find.text('Product-1-user-1'), findsOneWidget);
    //
    //Second scenario: log out
    _onPressedLogout();
    await tester.pump();
    expect(find.byType(AuthPage), findsOneWidget);
    //
    //Third scenario: log in with user-2
    _onPressedLogInUser2();
    await tester.pump();
    expect(find.text('Waiting for authentication'), findsOneWidget);
    //after 1 second
    await tester.pump(Duration(seconds: 1));
    expect(find.byType(ProductPage), findsOneWidget);
    await tester.pump();
    expect(find.text('Waiting for products'), findsOneWidget);
    await tester.pump(Duration(seconds: 1));
    //We get Two products for user-2
    expect(find.text('Product-1-user-2'), findsOneWidget);
    expect(find.text('Product-2-user-2'), findsOneWidget);
  });
}
```


Here you find the full operational test ([link](https://github.com/GIfatahTH/states_rebuilder/tree/master/states_rebuilder_package/test/injected_a_to_z/05-authentication_and_fetch_products_test.dart))

To see more complete apps, link to: 
* [**User posts and comments (Using global functional injection)**](https://github.com/GIfatahTH/states_rebuilder/tree/master/examples/007-2-clean_architecture_dane_mackier_app_with_functional_injection)
* [**Todo MVC with immutable state and firebase cloud service (Using global functional injection)**](https://github.com/GIfatahTH/states_rebuilder/tree/master/examples/009-1-2-clean_architecture_todo_mvc_cloud_firestore_immutable_state_with_functional_injection)
* [**Todo MVC with mutable state and sharedPreferences for persistence (Using global functional injection)**](https://github.com/GIfatahTH/states_rebuilder/tree/master/examples/009-2-2-clean_architecture_todo_mvc_mutable_state-with__functional_injection)
* [**Todo MVC following flutter_bloc library approach (Using global functional injection)**](https://github.com/GIfatahTH/states_rebuilder/tree/master/examples/09-3-2-todo_mvc_the_flutter_bloc_way_with__functional_injection)


## Tutorial contents :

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
