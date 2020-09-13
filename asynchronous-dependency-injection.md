## Asynchronous Dependency Injection



With states_rebuilder as dependency injection you can :
* Inject a primitive value or enum :
    ```dart
    Inject<int>(()=> 10);
    ```
* Inject service classes :
    ```dart
    Inject<Foo>(()=> Foo());
    ```
* Inject service classes via interface (loose dependence)
    ```dart
    Inject<FooInterface>(()=> Foo());
    ```
* Inject devolvement dependent implementation
    ```dart
    Inject<FooInterface>.interface({
        'dev' :() => FooDev(),
        'prod' :() => FooProd(),
    });
    ```
* Inject future and streams
    ```dart
    Inject<Foo>(()=> fooFuture()),
    Inject<Foo>(()=> fooStream()),
    ```
To consume any of the above injected model you can use :
```dart
IN.get<Foo>(); // to get the injected instance (equivalent to Injector.get<Foo>())
RM.get<Foo>(); // to get the injected instance decorated with ReactiveModel  (equivalent to Injector.getAsReactive<Foo>())
```

The limitation is that we can not inject a future that depended on another future until we are sure that the firs future resolves.

Normally to inject coupled futures we use this pattern:

```dart
Injector(
    //Inject the first future
    inject : [ Inject<FutureA>.future( ()=> futureA() ) ],
    builder : (context){
        //Make the app await for the futureA to resolve
        return WhenRebuilderOr(
            observe : ()=> RM.get<FutureA>(),
            onWaiting : () => CircularProgressIndicator(),
            builder :(context, futureARM) {
                //Inject the second future after futureA is ready
                return Injector(
                    inject : [Inject(()=> futureB( futureARM.value ))],
                    builder : (context){
                        //await for the second future 
                        return WhenRebuilderOr(
                            observe : ()=> RM.get<FutureB>(),
                            onWaiting : () => CircularProgressIndicator(),
                            builder :(context, futureBRM) {
                                //
                                //Here we are ready to use the value of the futureA and futureB are ready
                                
                                final futureAValue = IN.get<FutureA>();
                                final futureBValue = IN.get<FutureB>();
                            }
                    )
            }
        )
    }
)
```

Imagine you have three dependent future!!

In a real situation it is common to have three dependent futures :
* A plugging (ex: SharedPreferences ).
* A repository that uses the plugging. We must wait until it is initialized before we can inject the repository.
* A service class that used the repository. We can not inject it before both futures are ready.

With asynchronous dependency injection, you can easily inject dependent asynchronous objects.

Let's reproduce the above example with tree futures:

```dart
Injector(
    inject: [
        //Inject the first future
        Inject<FutureA>.future(() => futureA()),
        //Inject the second future
        Inject<FutureB>.future(
          () async => futureB(await RM.get<FutureA>().stateAsync),
        ),
        Inject<FutureC>.future(
          () async => futureC(await RM.get<FutureB>().stateAsync),
        ),
    ],
    builder: (context) {
        return WhenRebuilderOr(
        observe: () => RM.get<FutureC>(),
        onWaiting: () => CircularProgressIndicator(),
        builder: (context, futureCRM) {
            //
            //here the three future are resolved and their values can be obtained
            final futureAValue = IN.get<FutureA>();
            final futureBValue = IN.get<FutureB>();
            final futureCValue = IN.get<FutureC>();
          },
        );
    },
),
```
Notes that the three future are available to be used in all the app not only the third future.

In this version, I added the `stateAsync` getter which is the value of the ReactiveModel wrapped inside a Future.

Example:
* [Plugging-Repository-Service example](#Plugging-Repository-Service-example)
* [Flavor environment example](#Flavor-environment-example)

## Plugging-Repository-Service example

Here is a working demo example of a plugging, repository, service dependent futures:
```dart
void main() {
  runApp(MaterialApp(home: App()));
}

class Plugging {

  Plugging _instance;
  final String message = 'Hi I am Plugging';


  Future<Plugging> init() {
    return Future.delayed(
      Duration(seconds: 2),
      () {
        if (Random().nextBool()) {
          throw Exception('ERROR');
        }
        _instance = Plugging();
        return _instance;
      },
    );
  }

  Future<int> getSecretNumber() {
    return Future.delayed(Duration(seconds: 1), () => 700007);
  }
}

class Repository {
  Repository(this.plugging);

  final Plugging plugging;
  final String message = 'Repository';

  Future<String> fetchSecretNumber() async {
    await Future.delayed(Duration(seconds: 1));
    final secret = await plugging.getSecretNumber();
    return 'The Secret Number is $secret';
  }
}

class SecretService {
  SecretService(this.repository);

  final Repository repository;

  Future<String> fetchSecretNumber() async {
    final secret = await repository.fetchSecretNumber();
    return 'Secret from service : $secret';
  }
}

class App extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Injector(inject: [
      Inject.future(() => Plugging().init()),
      Inject.future(
        () async {
          final plugging = await RM.get<Plugging>().stateAsync;
          await Future.delayed(Duration(seconds: 1));
          return Repository(plugging);
        },
      ),
      Inject.future(
        () async => SecretService(
          await RM.get<Repository>().stateAsync,
        ),
      ),
    ], builder: (context) => HomePage(),
    );
  }
}

class HomePage extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(),
      body: Center(
        child: Column(
          children: [
            WhenRebuilder<Plugging>(
              onIdle : ()=> Container(),
              observe: () => RM.get<Plugging>(),
              onWaiting: () => CircularProgressIndicator(),
              onError: (e) => Text('${e.message}'),
              builder: (context, pluggingRM) {
                return Text('${pluggingRM.value.message}');
              },
            ),
            WhenRebuilderOr<Repository>(
              observe: () => RM.get<Repository>(),
              onWaiting: () => CircularProgressIndicator(),
              onError: (e) => Text('${e.message}'),
              builder: (context, repositoryRM) {
                return Text('${repositoryRM.value.message}');
              },
            ),
            WhenRebuilderOr<String>(
              observe: () => RM.get<SecretService>().future(
                (SecretService state, Future<SecretService> stateAsync){
                  stateAsync.then(
                      (SecretService data) => data.fetchSecretNumber(),
                  )
                }
              ),
              onWaiting: () => CircularProgressIndicator(),
              onError: (e) => Text('${e.message}'),
              builder: (context, secretServiceRM) {
                return Text('${secretServiceRM.value}');
              },
            )
          ],
          mainAxisAlignment: MainAxisAlignment.spaceAround,
          crossAxisAlignment: CrossAxisAlignment.center,
        ),
      ),
    );
  }
}
```

> For asynchronous global function injection head to [link](08-00-functional_injection)


## Flavor environment example

```dart
void main() {
  Injector.env = 'prod';
  runApp(MyApp());
}

class MyApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Injector(
      inject: [
        Inject.interface({
          'prod': () => Future.delayed(
                Duration(seconds: 2),
                () => 'Production',
              ),
          'dev': () => Future.delayed(
                Duration(seconds: 2),
                () => 'Development',
              ),
        }),
      ],
      builder: (_) {
        return MaterialApp(
          home: HomePage(),
        );
      },
    );
  }
}

class HomePage extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(),
      body: WhenRebuilderOr(
        observe: () => RM.get<String>()
          ..setState(
            (s) => 'You are in the $s environment',
            shouldAwait: true,
          ),
        onWaiting: () => Center(child: CircularProgressIndicator()),
        builder: (_, rm) => Center(child: Text('${IN.get<String>()}')),
      ),
    );
  }
}
```