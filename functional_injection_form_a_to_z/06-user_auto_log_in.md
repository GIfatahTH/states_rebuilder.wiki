
## Models

```dart
//Simple user model
class User {
  final String userId;
  final String token;

  User({this.userId, this.token});
}
```

## Repository:

```dart
abstract class ILocalStorage {
  //Almost all plugging need to be initialized before used
  Future<ILocalStorage> init();

  T getValue<T>(String key);
  Future<bool> setValue<T>(String key, T value);
}

abstract class IAuthRepository {
  Future<User> login({String name, String email});
}
```
## Implementation of the repositories (data_source):
```dart
//this is an example of using SharedPreferences as our localStorage
//We can use any local storage library
class SharedPreferencesImp extends ILocalStorage {
  SharedPreferences _prefs;
  @override
  Future<ILocalStorage> init() async {
    _prefs = await SharedPreferences.getInstance();
    return this;
  }

  @override
  T getValue<T>(String key) {
    if (T is int) {
      return _prefs.getInt(key);
    }
    /*
    if (T is String) {
      return _prefs.getString(key);
    }
    if (T is double) {
      return _prefs.getDouble(key);
    }
    */
    throw UnimplementedError();
  } 

  @override
  Future<bool> setValue<T>(String key, T value) {
    if (T is int) {
      return _prefs.setInt(key, value);
    }
    /*
    if (T is String) {
      return _prefs.setString(key, value);
    }
    if (T is double) {
      return _prefs.setDouble(key, value);
    }
    */
    throw UnimplementedError();
  }
}
```
```dart
class AuthRepositoryImp implements IAuthRepository {
  @override
  Future<User> login({String name, String email}) {
    throw UnimplementedError();
  }
}
```

## business logic (Service)
service classes are the link between UI and implementation of repositories (data_sources).
```dart
class AuthService {
  final ILocalStorage localStorage;
  final IAuthRepository authRepository;
  AuthService({this.localStorage, this.authRepository});
  User user;
  Future<void> autoLogin() async {
    final token = localStorage.getValue<String>('User-token');
    //Some checks if token is valid

    //
    //get the saved use name and user email from the local storage
    final userName = localStorage.getValue<String>('User-name');
    final userEmail = localStorage.getValue<String>('User-email');

    //try to auto log in
    user = await authRepository.login(name: userName, email: userEmail);
  }
}
```

## Injection

```dart
//use injectedFuture
final localStorage = RM.injectFuture<ILocalStorage>(
  () => SharedPreferencesImp().init(),
);

final authRepository = RM.inject<IAuthRepository>(() => AuthRepositoryImp());

final authService = RM.injectFuture(
  () async => AuthService(
    //as the state of localStorage is not available until it is initialized,
    //we have to await for it.
    localStorage: await localStorage.stateAsync,
    authRepository: authRepository.state,
  ),
);
```

## The UI

```dart
class MyApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    //use of futureBuilder to limit the rebuild to this widget only
    return authService.futureBuilder(
      future: (state, asyncState) => asyncState.then((s) => s.autoLogin()),
      //onWaiting will be invoked while the app is waiting for the local to initialize
      //and for the autoLogin to get data.
      onWaiting: () => Text('Waiting for auto login'),
      // onError: null, // if onError is null, the onData is called instead
      onError: (e) => Text(e.message),
      onData: (data) =>
          authService.state.user == null ? AuthPage() : HomePage(),
    );
  }
}

class AuthPage extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Text('Auth Page');
  }
}

class HomePage extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Text('Product Page : ${authService.state.user.userId}');
  }
}
```

## Testing

Mocking the  repositories

```dart
class FakeLocalStorage implements ILocalStorage {
  final bool shouldThrow;
  //FakeLocalStorage can be instantiated with initial values
  //used for test (see later)
  final Map<String, dynamic> preFilledValue;

  FakeLocalStorage({this.preFilledValue, this.shouldThrow = false});
  //Fake local storage container
  Map<String, dynamic> _prefs;
  @override
  Future<ILocalStorage> init() async {
    await Future.delayed(Duration(seconds: 1));
    if (shouldThrow) {
      throw Exception('Some Error message');
    }
    _prefs = preFilledValue ?? {};
    return this;
  }

  @override
  T getValue<T>(String key) {
    try {
      return _prefs[key] as T;
    } catch (e) {
      throw Exception('Local storage error');
    }
  }

  @override
  Future<bool> setValue<T>(String key, T value) async {
    await Future.delayed(Duration(seconds: 1));
    _prefs[key] = value;
    return true;
  }
}
```
```dart
class FakeAuthRepository extends IAuthRepository {
  FakeAuthRepository();
  @override
  Future<User> login({String name, String email}) async {
    //
    await Future.delayed(Duration(seconds: 1));

    if (name == 'user-1') {
      return User(userId: 'user-1', token: 'token-1');
    }
    return null;
  }
}
```

```dart

void main() {
  // inject the fake implementations
  localStorage.injectFutureMock(() {
    return FakeLocalStorage().init();
  });
  authRepository.injectMock(() => FakeAuthRepository());
  //
  testWidgets('First build with no user auto logged', (tester) async {
    await tester.pumpWidget(Directionality(
      textDirection: TextDirection.ltr,
      child: MyApp(),
    ));
    //localStorage is waiting for init method
    expect(localStorage.isWaiting, isTrue);
    expect((localStorage.state as FakeLocalStorage), isNull);
    //authService is waiting because localStorage is waiting
    expect(authService.isWaiting, isTrue);
    expect(find.text('Waiting for auto login'), findsOneWidget);
    //
    //After 1 second
    await tester.pump(Duration(seconds: 1));
    //localStorage is successfully initialized
    expect(localStorage.hasData, isTrue);
    expect((localStorage.state as FakeLocalStorage)._prefs, isNotNull);
    //We are waiting for autoLogin method
    expect(find.text('Waiting for auto login'), findsOneWidget);
    //
    //After another one second
    await tester.pump(Duration(seconds: 1));
    //not user is auto logged in, we expect to see the AuthPage
    expect(find.byType(AuthPage), findsOneWidget);
  });

  testWidgets('initial start with an auto logged user', (tester) async {
    //pre persist the auto logged user data
    localStorage.injectFutureMock(
      () {
        return FakeLocalStorage(preFilledValue: {
          'User-Token': 'user-1-token',
          'User-name': 'user-1',
          'User-email': 'user-1@mail.com'
        }).init();
      },
    );

    await tester.pumpWidget(
      Directionality(
        textDirection: TextDirection.ltr,
        child: MyApp(),
      ),
    );
    //
    //localStorage is waiting for init method
    expect(localStorage.isWaiting, isTrue);
    expect((localStorage.state as FakeLocalStorage), isNull);
    //authService is waiting because localStorage is waiting
    expect(authService.isWaiting, isTrue);
    expect(find.text('Waiting for auto login'), findsOneWidget);
    //
    //after one second
    await tester.pump(Duration(seconds: 1));
    //localStorage is successfully initialized
    expect(localStorage.hasData, isTrue);
    expect((localStorage.state as FakeLocalStorage)._prefs, isNotNull);
    //We are waiting for autoLogin method
    expect(find.text('Waiting for auto login'), findsOneWidget);
    //
    //after another second
    await tester.pump(Duration(seconds: 1));
    // the user is auto logged in, we expect to see the HomePage
    expect(find.byType(HomePage), findsOneWidget);
  });

  //
  testWidgets('initial build with error ', (tester) async {
    localStorage.injectFutureMock(
      () {
        return FakeLocalStorage(shouldThrow: true).init();
      },
    );
    await tester.pumpWidget(Directionality(
      textDirection: TextDirection.ltr,
      child: MyApp(),
    ));
    //
    //localStorage is waiting for init method
    expect(localStorage.isWaiting, isTrue);
    expect((localStorage.state as FakeLocalStorage), isNull);
    //authService is waiting because localStorage is waiting
    expect(authService.isWaiting, isTrue);
    expect(find.text('Waiting for auto login'), findsOneWidget);
    //
    await tester.pump(Duration(seconds: 1));
    //the localStorage fails to initialize and throws an error
    expect(localStorage.hasError, isTrue);
    //the authService has error because the localStorage has error
    expect(authService.hasError, isTrue);
    expect(find.text('Some Error message'), findsOneWidget);
    //
  });
}
```

Here you find the full operational test ([link](https://github.com/GIfatahTH/states_rebuilder/tree/master/states_rebuilder_package/test/injected_a_to_z/06-user_auto_logg_in.dart))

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
