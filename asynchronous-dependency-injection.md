## Asynchronous Dependency Injection

In a real situation it is common to have many asynchronously dependent object fro example :
* A plugging (ex: SharedPreferences ).
* A repository that uses the plugging. We must wait until it is initialized before we can inject the repository.
* A service class that used the repository. We can not inject it before both futures are ready.

With states_rebuilder, you can easily inject dependent asynchronous objects.

```dart
Injector(
    inject: [
        //Inject the first future
        Inject<Plugging>.future(() => Plugging()),
        //Inject the second future
        Inject<Repository>.future(
          () async => Repository(await RM.get<Plugging>().stateAsync),
        ),
        Inject<Service>.future(
          () async => Service(await RM.get<Repository>().stateAsync),
        ),
    ],
    builder: (context) {
        return WhenRebuilderOr(
        observe: () => RM.get<Service>(),
        onWaiting: () => CircularProgressIndicator(),
        builder: (context, futureCRM) {
            //Here All the futures are completed and their values can be obtained
            final plugging = IN.get<Plugging>();
            final repository = IN.get<Repository>();
            final service = IN.get<Service>();
          },
        );
    },
),
```
Fore more detailed discussion see [here](changelog/v-2.0.0.md)
