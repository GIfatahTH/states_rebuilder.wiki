To inject dependency in `states_rebuilder`, you can use:
* `Injector` widget (old approach):
    * Injection
        ```dart
        Injector(
            inject : [Inject(()=>Foo())]
            builder:(context)=> MyWidget(),
        )
        ```
    * To consume an injected model:
        ```dart
        final ReactiveModel<Foo> fooRM = RM.get<Foo>();
        //to get the state
        final Foo foo = fooRM.state;
        //to set the state
        fooRM.setState((s)=> ....);
        ```
    * In test we can inject a fake implementation fo `Foo`.
        ```dart
        Injector.enableTestMode = true;
        Injector(
            inject : [Inject(()=>FooFake())] //inject FooFake
            builder:(context)=> MyWidget(),
        )
        ```

* Global Functional injection (newer approach):
    * Injection:
        ```dart
        //Although foo is global, the state is not.
        //The state is automatically cleaned when no longer used.
        //The state is easily mocked and tested
        final Injected<Foo> foo = RM.inject(()=> Foo());
        ```
    * To consume an injected model:
        Use the global `foo` variable
        ```dart
        //to get the state
        final Foo foo = foo.state;
        //to set the state
        foo.setState((s)=> ....);
        ```
    * In test we can inject a fake implementation fo `Foo`.
        ```dart
        //Using a fake implementation of Foo in test
        foo.injectMock(()=> FooFake())
        ```

Global functional injection, use good global variables, not evil ones. They are accessible from anywhere, making them practical and useful at the same time the state they refer to is cleaned up when not in use and it is easily mocked and tested.

In this tutorial, I will go with functional injection form basic concepts to more advanced once.
To allow me focus on states_rebuilder concepts rather than Flutter ones, I choose to relay on tests so that the UI is very basic.
Another benefic of using the test approach is that I want to show how easy testing a code written with `states_rebuilder`.

## Tutorial content:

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
12. [Side effects without BuildContext](11-side_effects_without_buildContext)13. [Timer example](12.timer)
14. [countdown timer example](13-count_down_timer)
15. [Search app](14-search_app)
16. [Localizations example](15-localizations)
17. [Localizations with plurals example](16-localizations_with_plurals)
18. [Persist the state in a localStorage](17-persisting_the_state)
19. [Inherited inject (Widget-wise injection)](17-inherited_inject)
20. [Exceptions](17-exceptions)
21. [Debugging](18-debug_printing)
22. [Performance](19-performance)