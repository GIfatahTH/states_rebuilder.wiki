This is an easy to use implementation of the new Navigator version 2 API.

## InjectedNavigator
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
         // OR inside Page2 you can use `context.routeData.pathParams['id']`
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
         // OR inside Page4 you can use `context.routeData.queryParams['age']`
         return Page4(age: age);
        },
        // Using sub routes
        '/page5': (RouteData data) => RouteWidget(
              builder: (Widget routerOutlet) {
                return MyParentWidget(
                  child: routerOutlet;
                  // OR inside MyParentWidget you can use `context.routerOutlet`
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

* Dynamic link routs:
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
    
* Custom Regular expression routs:
