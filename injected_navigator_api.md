This is an easy to use implementation of the new Navigator version 2 API.

## InjectedNavigator
### routes
The first step to set Navigator 2 API is to define how route names are mapped to their corresponding pages using `RM.injectNavigator` method:

```dart
  final InjectedNavigator myNavigator = RM.injectNavigator(
     // Define your routes map
     routes: {
       '/': (RouteData data) => Home(),
        // redirect all paths that starts with '/home' to '/' path
       '/home/*': (RouteData data) => data.redirectTo('/'),
       '/page1': (RouteData data) => Page1(),
       '/page1/page11': (RouteData data) => Page11(),
       '/page2/:id': (RouteData data) {
         // Extract path parameters from dynamic links
         final id = data.pathParams['id'];
         // Or inside Page2 you can use `context.routeData.pathParams['id']`
         return Page2(id: id);
        },
       '/page3/:kind(all|popular|favorite)': (RouteData data) {
         // Use custom regular expression
         final kind = data.pathParams['kind'];
         return Page3(kind: kind);
        },
       '/page4': (RouteData data) {
         // Extract query parameters from links
         // Ex link is `/page4?age=4`
         final age = data.queryParams['age'];
         // Or inside Page4 you can use `context.routeData.queryParams['age']`
         return Page4(age: age);
        },
        // Using sub routes
        '/page5': (RouteData data) => RouteWidget(
              builder: (Widget routerOutlet) {
                return MyParentWidget(
                  child: routerOutlet;
                  // Or inside MyParentWidget you can use `context.routerOutlet`
                )
              },
              routes: {
                '/': (RouteData data) => Page5(),
                '/page51': (RouteData data) => Page51(),
              },
            ),
     },
   );
```

The first parameter is `routes` which is of type `Map<String, Widget Function(RouteData)>`.

The map entries of the `routes` parameter can be:
* Simple routes such as:
    ```dart
        '/': (RouteData data) => Home(),
        '/page1': (RouteData data) => Page1(),
    ```

* Simple nested routes:
    ```dart
        '/': (RouteData data) => Home(),
        '/page1': (RouteData data) => Page1(),
        '/page1/page11': (RouteData data) => Page11(),
        '/page1/page11/page111': (RouteData data) => Page111(),
        '/page1/page11/page111/page1111': (RouteData data) => Page1111(),
    ```   
    When the app first starts and if the initial location is set to `/page1/page11/page111/page1111`, the route stack will hold `['/', '/page1', '/page1/page11', '/page1/page11/page111', '/page1/page11/page111/page111']`. That is, the five pages are inflated on top of each other.

    But if you are in page `'/'` and you navigate to `/page1/page11/page111/page1111` using `myNavigator.to` method, the route stack will hold only two pages: `['/', '/page1/page11/page111/page111']`.

    You can navigate to `/page1/page11/page111/page1111` and inflate all intermediate routes using `myNavigator.toDeeply`. [see later]().

    You can simplify the routes above using `RouteWidget`:
    ```dart
        '/': (RouteData data) => Home(),
        '/page1': (RouteData data) => RouteWidget(
            routes: {
                '/': (RouteData data) => Page1(),
                '/page11': (RouteData data) => RouteWidget(
                    routes: {
                        '/': (RouteData data) => Page11(),
                        '/page111': (RouteData data) => Page111(),
                        '/page111/page1111': (RouteData data) => Page1111(),
                    },
                ),
            }
        ),
    ```
    Both way of writing routes are equivalent.

* Dynamic link routes:
    ```dart
        '/': (RouteData data) => Home(),
        '/books/': (RouteData data) => Books(),
        '/books/:bookId': (RouteData data) {
            final bookId = data.pathParam['bookId'];
            return BooksDetails(bookId: bookId),
            // Or just return BooksDetails() without parameters and get the book id using:
            // `context.routeData.pathParam['bookId']` inside the builder method of BooksDetails.
        },
        '/books/:bookId/authors': (RouteData data) => data.redirectTo('/authors'),
        '/authors': (RouteData data) {
            // As we are redirected here from '/books/:bookId/authors' we can get the book id.
            final bookId = data.pathParam['bookId'];

            // The location we are redirected from.
            // For example `books/1/authors`
            final redirectedFrom = data.redirectedFrom; 
            return Authors();
        },
        '/authors/:authorId': (RouteData data) {
            final authorId = data.pathParam['authorId'];
            return AuthorDetails();
        },
    ```   

    From the exposed `RouteData` we can get useful routing information. Let's suppose we are navigating to `books/1` url:
    * `RouteData.location`: holds the current location we are navigating to. (`books/1` in our example).
    * `RouteData.path`: the current resolved route path.(`books/:bookId` in our example).
    * `RouteData.baseLocation`: the base parent location.(`/` in our example). [see later]()
    * `RouteData.pathParams`: a map of extracted path parameters.(`{'bookId'; '1'}` in our example).
    * `RouteData.queryParams`: a map of extracted query parameters.(`{}` in our example). But if the navigation url is `books/1?q=1`, the `queryParams` equals `{'q': '1'}`;
    * `RouteData.redirectedFrom`: the location we are redirected from.(`null` in our example). But if we are navigating to `books/1/authors` we will be redirected to `/authors` route. From their we `redirectedFrom` will be equal to `books/1/authors`. [see later]()
    
* Custom Regular expression routes:
    ```dart
        '/page3/:kind(all|popular|favorite)': (RouteData data) {
            // Use custom regular expression
            final kind = data.pathParams['kind'];
            // Or in any child of Page3, you can use context.pathParams
            return Page3(kind: kind);
        },
    ```   
    You can pass path parameters using regular expression.
    `/page/:name(ANY_VALID_REG_EXPRESSION)`
    What's between parenthesis is the regular expression.

    If the regular expression is invalid, the route is considered unknown.

    A star (*) matches all sub paths:
    - `/*` or just `*`, matches all location urls.
    - `/page1/*`, matches all location urls that starts with `/page1`.

* `RouteWidget`:    
   `RouteWidget` is used for multiple reasons: 
   * For organization:
        Let's take this routes map:  
        ```dart
        routes: {
               '/': (RouteData data) => Home(),
               '/page1': (RouteData data) => Page1(),
               '/page1/page11': (RouteData data) => Page11(),
               '/page1/page11/page111': (RouteData data) => Page111(),
               '/page1/page11/page111/page1111': (RouteData data) => Page1111(),
        }
        ```
        You can simplify the routes above using `RouteWidget`:
         
        ```dart
        routes: {
            '/': (RouteData data) => Home(),
            // '/page1' is considered the route name of this sub route.
            '/page1': (RouteData data) => RouteWidget(
                routes: {
                    // '/' here means the home page of '/page1' route, which is '/page1'
                    '/': (RouteData data) => Page1(),
                    '/page11': (RouteData data) => RouteWidget(
                        routes: {
                            '/': (RouteData data) => Page11(),
                            '/page111': (RouteData data) => Page111(),
                            '/page111/page1111': (RouteData data) => Page1111(),
                        },
                    ),
                }
            ),
        }
        ```
        Both way of writing routes are equivalent.
    
    * For custom page transition animation:
        You can dedicate a particular page transition to a specified route.
        ```dart
              final myNavigator = RM.injectNavigator(
                // Default transition
                transitionDuration: RM.transitions.leftToRight(),
                routes: {
                  '/': (_) => HomePage(),
                  '/Page1': (_) => RouteWidget(
                        builder: (_) => Page1(),
                        // You can use one of the predefined transitions
                        transitionsBuilder: (context, animation, secondAnimation, child) {
                          // Custom transition implementation
                          return ...;
                        },
                      ),
                  '/page2': (_) => Page2(),
                },
              );
        ```
        pages `'/'` and `'/page2'` will use the default transition whereas `'/page1'` will use its own defined custom page transition. [See later]()
    * For sub routes (nested routes):
        ```dart
            // '/page5' is the name of the sub route
            '/page5': (RouteData data) => RouteWidget(
              builder: (Widget routerOutlet) {
                return MyParentWidget(
                  child: routerOutlet;
                  // Or inside MyParentWidget you can use `context.routerOutlet`
                )
              },
              routes: {
                '/': (RouteData data) => Page5(),
                '/page51': (RouteData data) => Page51(),
              },
            ),
        ```
        Each sub route has its own stack of pages.
        The builder method is used to wrap the route outlet inside another widget. Only the outlet widget  will be animated on page transition. [See later]()



To navigate imperatively:

  ```dart
  myNavigator.to('/page1');
  myNavigator.toReplacement('/page1', argument: 'myArgument');
  myNavigator.toAndRemoveUntil('/page1', queryParam: {'id':'1'});
  myNavigator.back();
  myNavigator.backUntil('/page1');
  ```

To navigate declaratively:

  ```dart
  myNavigator.setRouteStack(
    (pages){
      // exposes a copy of the current route stack
      return [...newPagesList];
    }
  )
  ```

To navigate to pageless routes, show dialogs and snackBars without `BuildContext`:

  ```dart
  RM.navigate.to(HomePage());
  RM.navigate.toDialog(AlertDialog( ... ));
  RM.scaffoldShow.snackbar(SnackBar( ... ));
  ```
For more information on navigation see [see later]()

### initialLocation
  By default when the app first tarts it will route to `'/'`. You can change this default behavior by setting the `initialLocation`.
   Let's take this route
   
```dart
routes: {
    '/': (RouteData data) => Home(),
    '/page1': (RouteData data) => Page1(),
    '/page1/page11': (RouteData data) => Page11(),
    '/page1/page11/page111': (RouteData data) => Page111(),
    '/page1/page11/page111/page1111': (RouteData data) => Page1111(),
}
```   

When the app first starts and if the initial location is set to `/page1/page11/page111/page1111`, the route stack will hold `['/', '/page1', '/page1/page11', '/page1/page11/page111', '/page1/page11/page111/page111']`. That is, the five pages are inflated on top of each other.

The same thing happens in deep linking. [see later]()

### unknownRoute
The widget to display if the location fails to resolve to any of the known routes. It exposes the location url to go to.

### builder
The builder parameters is used to wrap the router outlet widget with other widgets. 

In the following example the entire app is wrapped with a `Scaffold` that has an `AppBar` where the title displays the current location the app is in.
```dart
 final myNavigator = RM.injectNavigator(
   builder: (Widget routeOutlet) {
      // If you extract this Scaffold to a Widget class, you do not
      // need to use the Builder widget
     return Scaffold(
       appBar: AppBar(
         title: OnReactive( // It reactive to routeData
           () => Builder( // Needed only to get a child BuildContext
             builder: (context) {
               final location = context.routeData.location;
               return Text('Routing to: $location');
             },
           ),
         ),
       ),
       body: routeOutlet,
     );
   },
   routes: {
     '/': (_) => HomePage(),
     '/Page1': Page1(),
   },
 );
```

The builder callback exposes the route outlet widget. You can also obtain the route outlet widget in any of the child widget tree using `context.routeOutlet` relying of the InheritedWidget mechanism.

Notice that the `InjectedNavigator` is a reactive state so we can listen to it using `ReactiveStatelessWidget`. [see late]()


### pageBuilder
By default pages are wrapped with the appropriate `MaterialPage` ro `CupertinoPage` depending on whether you use `MaterialApp.router` or `CupertinoApp.router`.
In case you want to provide your own `Page` implementation you can use `pageBuilder` parameter.

```dart
pageBuilder: (MaterialPageArgument arg) {
   return MaterialPage(
     key: arg.key,
     child: arg.child,
     name: arg.name,
     arguments: arg.arguments,
     maintainState: arg.maintainState,
     fullscreenDialog: arg.fullscreenDialog,
   );
},
```
The pageBuilder exposes `MaterialPageArgument` object.
```dart
MaterialPageArgument({
  LocalKey? key,
  required Widget child,
  String? name,
  Object? arguments,
  required bool maintainState,
  required bool fullscreenDialog,
})
```
### shouldUseCupertinoPage
### transitionsBuilder
By default, depending on the target platform, Flutter choses the adequate page transition animation for all routes.

You can provide you own page transition to override the default transition for all routes using `transitionsBuilder`

```dart
 final myNavigator = RM.injectNavigator(
   transitionsBuilder: (context, animation, secondaryAnimation, child) {
     return // Your page transition implementation
   },
   routes: {
     ... 
   },
 );
```

You can also use one of the predefined transitions using `RM.transitions`

```dart
 final myNavigator = RM.injectNavigator(
   transitionsBuilder: RM.transitions.leftToRight(),
   routes: {
     ... 
   },
 );
```

You can also force pages to transit without animation using `RM.transitions.none()`

```dart
 final myNavigator = RM.injectNavigator(
   transitionsBuilder: RM.transitions.none(),
   routes: {
     ... 
   },
 );
```

The `transitionsBuilder` defined here will be use for all routes. In case you want, you have the ability to override this global behavior for a particular route or just for a particular call of navigation.[see later]()

### transitionDuration
Define a duration for the transition animation.
### onNavigate
This is a call back that fires every time a location is successfully resolved and just before navigation.
You can use this callback for globule redirection.

It exposes the current state of the `InjectedNavigator`  (`RouteData`).

Let's take this example:
```dart
  final myNavigator = RM.injectNavigator(
    onNavigate: (RouteData data) {
      final toLocation = data.location;
      if (toLocation == '/homePage' && userIsNotSigned) {
        return data.redirectTo('/signInPage');
      }
      if (toLocation == '/signInPage' && userIsSigned) {
        return data.redirectTo('/homePage');
      }
      //You can also check query or path parameters
      if (data.queryParams['userId'] == '1') {
        return data.redirectTo('/superUserPage');
      }
    },
    routes: {
      '/signInPage': (RouteData data) => SignInPage(),
      '/homePage': (RouteData data) => HomePage(),
    },
  );
```
If the app is navigating to `'/homePage'` and if the user is not signed yet, the app is redirected to navigate to the sign in page.

Also if the app is navigating to `'/signInPage'` and if the user is already signed, the app is redirected to navigate to the home screen. 

You can check for any property the `RouteData` exposes.
[see later]()

### onNavigateBack
This callback is fired every time a route is removed and the app navigate back.
It can be used to prevent leaving a page unless data is validated.

 ```dart
  final myNavigator = RM.injectNavigator(
    onNavigateBack: (RouteData data) {
      final backFrom = data.location;
      if (backFrom == '/SingInFormPage' && formIsNotSaved) {
        RM.navigate.toDialog(
          AlertDialog(
            content: Text('The form is not saved yet! Do you want to exit?'),
            actions: [
              ElevatedButton(
                onPressed: () => RM.navigate.forceBack(),
                child: Text('Yes'),
              ),
              ElevatedButton(
                onPressed: () => RM.navigate.back(),
                child: Text('No'),
              ),
            ],
          ),
        );

        return false;
      }
    },
    routes: {
      '/SingInFormPage': (RouteData data) => SingInFormPage(),
      '/homePage': (RouteData data) => HomePage(),
    },
  );
 ```

Here if the app is navigating back from sign in form page and if the form is not saved yet, the back navigation is cancelled and a `Dialog` is popped asking for back navigation confirmation.

If the user chooses No, the app stays in the sign form page. In contrast if the user choose YES, the app is forcefully popped and both the `Dialog` and the sign in form page are removed from the routing stack.

## debugPrintWhenRouted
If set to true, a message is printed in the console informing us about the state of the navigation.



This is the full `RM.injectedNavigator` API
```dart
InjectedNavigator injectNavigator({
  required Map<String, Widget Function(RouteData)> routes,
  String? initialLocation,
  Widget Function(String)? unknownRoute,
  Widget Function(Widget)? builder,
  Page<dynamic> Function(MaterialPageArgument)? pageBuilder,
  bool shouldUseCupertinoPage = false,
  Widget Function(BuildContext, Animation<double>, Animation<double>, Widget)? transitionsBuilder,
  Duration? transitionDuration,
  Redirect? Function(RouteData)? onNavigate,
  bool? Function(RouteData)? onNavigateBack,
  bool debugPrintWhenRouted = false,
})
````


