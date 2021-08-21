- [Injected interface](rm_injected_api)
- [setState method](set_state_api)
- [widget listeners](widget_listener_api)
- [refresh method](refresh_api)
- [RM.injectedCRUD](injected_crud_api)
- [RM.injectedAuth](injected_auth_api)
- [RM.injectedTheme](injected_theme_api)
- [RM.injectedI18N](injected_i18n_api)
- [RM.injectAnimation](injected_animation_api)
- [RM.injectedTextEditing and RM.injectedForm](injected_text_editing_api)
- [RM.injectedScrolling](injected_scrolling_api)
- [Widget-wise state (Overriding state)](state_widget_wise_api)
- [Navigation, show dialogs and snackBars without BuildContext](navigation_dialog_scaffold_without_BuildContext_api)
- [state persistance](state_persistance_api)
- [undo and redo state](undo_redo_api)



//Used to listen to a future.
On.future<F>(
    onWaiting: ()=> Text('Waiting..'),
    onError: (error, refresher) => Text('Error'),//Future can be reinvoked
    onData: (data)=> MyWidget(),
).future(()=> anyKindOfFuture);

//This widget subscribes to the `stateAsync` of the injected model.
//This is a one-time subscription of the `onWaiting` and `onError` and 
//ongoing subscription of `onData`
On.future<F>(
    onWaiting: ()=> Text('Waiting..'),//One-time subscription
    //On error, future can be reinvoked
    onError: (error, refresher) => Text('Error'),//One-time subscription
    onData: (data)=> MyWidget(),//Ongoing subscription
).listenTo(model);

///Used with injectedCRUD. It watches the state of the backend service
On.crud(
    onWaiting: ()=> Text('Waiting..'),//The querying is ongoing
    onError: (error, refresh) => Text('Error'),// The querying fails
    onResult: (result)=> MyWidget(),// The querying succeeds
).listenTo(injectedCRUD);

///Used with injectedAuth. It displays the right page depending on the signed user
On.auth(
    onWaiting: ()=> Text('Waiting..'),
    onUnsigned: ()=> AuthPage(),
    onSigned: ()=> HomeUserPage(),
).listenTo(injectedAuth);

///Listen to an injectedAnimation and set the animation tween implicitly of explicitly
On.animation(
    (animate) => Container(
        width: animate.call(selected ? 200.0 : 100.0),
        color: animate(selected ? Colors.red : Colors.blue),
        alignment: animate(selected ? Alignment.center : AlignmentDirectional.topCenter),
        child: const FlutterLogo(size: 75),
    ),
).listenTo(animation)

///List to an InjectedForm and control TextField inside its callback
On.form(
  () => Column(
    children: <Widget>[
        TextField(
            focusNode: email.focusNode,
            controller: email.controller,
            onSubmitted: (_) {
              password.focusNode.requestFocus();
            },
        ),
        TextField(
            focusNode: password.focusNode,
            controller: password.controller,
            onSubmitted: (_) {
              form.submitFocusNode.requestFocus();
            },
        ),    
    ],
  ),
).listenTo(form),

///Listen to an InjectedScrolling
On.scroll(
  (scroll) {
    if (scroll.isScrolling) {
      //While scrolling return an empty container
      return Container();
    }
    return FloatingActionButton(
      onPressed: () {},
    );
  },
).listenTo(scroll),