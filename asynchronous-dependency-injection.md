## Asynchronous Dependency injection



With states_rebuilder as dependency injection you can :
* inject a primitive value or enum :
    ```dart
    RM.inject<int>(()=> 10);
    //or
    10.inj();
    ```
* inject service classes :
    ```dart
    RM.inject<Foo>(()=> Foo());
    //Or
    Foo().inj<Foo>();
    ```
* inject service classes via interface (loose dependence)
    ```dart
    RM.inject<FooInterface>(()=> Foo());
    ```
* inject devolvement dependent implementation
    ```dart
    RM.injectFlavor<FooInterface>({
        'dev' :() => FooDev(),
        'prod' :() => FooProd(),
    });
    ```
* inject future and streams
    ```dart
    RM.injectFuture<Foo>(()=> fooFuture()),
    RM.injectStream<Foo>(()=> fooStream()),
    ```

Now, Imagine you have three dependent future.

In a real situation it is common to have three dependent futures :
* A plugging (ex: SharedPreferences ).
* A repository that uses the plugging. We must wait until it is initialized before we can inject the repository.
* A service class that used the repository. We can not inject it before both futures are ready.

With asynchronous dependency injection, you can easily inject dependent asynchronous objects.

```dart

final futureA = RM.injectFuture<FutureA>(() => futureA());
//futureB depends on future A
final futureB = RM.injectFuture<FutureA>(() => futureA.stateAsync);
//futureC depends on FutureB
final futureC = RM.injectFuture<FutureA>(() => futureB.stateAsync);

//In the widget tree
//We listen to futureC only
futureC.listen(
  child: On.or(
    //Will be displayed while the three futures are waiting
    onWaiting: () => CircularProgressIndicator(),
    or:(){
      //
      //here the three future are resolved and their values can be obtained
      final futureAValue = IN.get<FutureA>();
      final futureBValue = IN.get<FutureB>();
      final futureCValue = IN.get<FutureC>();
    },
  }
 )
)
```
Notes that the three future are available to be used in all the app not only the third future.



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

final plugging = RM.inject.future(() => Plugging().init());
final repository =  RM.inject.future(
        () async {
          final plugging = await RM.get<Plugging>().stateAsync;
          await Future.delayed(Duration(seconds: 1));
          return Repository(plugging);
        },
      );
final secretService = RM.inject.future(
        () async => SecretService(
          await RM.get<Repository>().stateAsync,
        ),
      );



class HomePage extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(),
      body: Center(
        child: Column(
          children: [
            plugging.listen(
              child: On.all(
                onIdle : ()=> Container(),
                onWaiting: () => CircularProgressIndicator(),
                onError: (e) => Text('${e.message}'),
                onData: () {
                  return Text('${plugging.state.message}');
                },
              )
            ),
            repository.listen(
              child: On.or(
                onWaiting: () => CircularProgressIndicator(),
                onError: (e) => Text('${e.message}'),
                or: () {
                  return Text('${repository.state.message}');
                },
              )
            ),
            secretService.listen(
              child: On.or(
                onWaiting: () => CircularProgressIndicator(),
                onError: (e) => Text('${e.message}'),
                or: () {
                  return Text('${secretService.state.message}');
                },
              )
            ),
          ],
          mainAxisAlignment: MainAxisAlignment.spaceAround,
          crossAxisAlignment: CrossAxisAlignment.center,
        ),
      ),
    );
  }
}
```

> For more information see [link](08-00-functional_injection)


## Flavor environment example

```dart
final config = RM.injectFlavor({
          'prod': () => Future.delayed(
                Duration(seconds: 2),
                () => 'Production',
              ),
          'dev': () => Future.delayed(
                Duration(seconds: 2),
                () => 'Development',
              ),
        }),

void main() {
  //Choose the working environment
  RM.env = 'prod';
  runApp(MyApp());
}



class HomePage extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(),
      body: config.listen(
        child: On.or(
          onWaiting: () => Center(child: CircularProgressIndicator()),
          or: () => Center(child: Text('${config.state)}')),
        )
      )
    );
  }
}
```