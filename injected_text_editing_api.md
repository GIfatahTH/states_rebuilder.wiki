`TextEditingController` is yet another controller that has a dedicated Injected state that will make it easier for us: 
- Create and automatically dispose of a `TextEditingController`,
- Associate the `TextEditingController` with a `TextField` or `TextFormField`,
- Change the value of the text and cache it,
- Easily work with a collection of TextFields (Form).
- Manage `FocusNote`, to dynamically change the focus to the next field to edit.

## Creation of the `InjectedTextEditing` state
Let's take the case of two `TextField`s: one for the email and the other for the password.
``` dart
final email =  RM.injectTextEditing():

final password = RM.injectTextEditing(
  text: '',
  selection: TextSelection.collapsed(offset: -1),
  composing: TextRange.empty,
  validator: (String? value) {
    if (value!.length < 6) {
      return "Password must have at least 6 characters";
    }
    return null;
  },
  autoValidate: true,
  autoDispose: true,
  onTextEditing :(password){
    //
  }
);
```
- `text`,` selection` and `composing` used as in Flutter.
- The `validator` callback returns an error string or null if the field is valid.
- By default, text input is automatically validated while the user is typing. If set to false, the input text is only validated by calling the `email.validate ()` method.
- The `InjectedTextEditing` is automatically deleted when it is no longer used. If you want to keep the data and use it in another `TextField`, set` autoDispose` to false.

## Link the InjectedTextEditing with a TextField:
```dart
//Basically, define only the controller
//No need to define onChange nor onSave callbacks
TextField(
    controller: email.controller,
),

//Or for full features
TextField(
    controller: email.controller,
    focusNode: email.focusNode, //It is auto disposed of.
    decoration:  InputDecoration(
        errorText: email.error, //To display the error message.
    ),
    onSubmitted: (_) {
        //Focus on the password TextField after submission
        password.focusNode.requestFocus();
    },
),
```

## Consuming the valid data after submission:
```dart
_submit() {
  if (email.isValid && password.isValid) {
      print('Authenticate with ${email.text} and ${password.text}');
  }
}
```
- You can reset any `TextField` to its initial text using:
```dart
email.reset();
password.reset();
```
## Working with forms:
If the application you are working on contains dozens of TextFields, it becomes tedious to process each field individually. `Form` helps us collect many TextFields and manage them as a unit.

### Injected the form state:
```dart
final form = RM.injectForm(
  //optional parameter
  autovalidateMode: AutovalidateMode.disable,
);
```
- `InjectedForm` has one optional parameter. “autovalidateMode” is of type “AutovalidateMode”. As in Flutter, It can take one of three enumeration values:
      - `AutovalidateMode.disable`: The form is validated manually by calling` form.validate()`
      - `AutovalidateMode.always`: The form is always validated
      - `AutovalidateMode.onUserInteraction`: The form is not validated until the user has started typing.

### Link InjectedForm to InjectedTextEditing states
In the user interface, we put the `TextField`s that we want to associate with the form inside the` On.form` widget:

```dart
On.form(
  () => Column(
    children: <Widget>[
        TextField(
            focusNode: email.focusNode,
            controller: email.controller,
            decoration: InputDecoration(
              errorText: email.error,
            ),
            onSubmitted: (_) {
              //request the password node
              password.focusNode.requestFocus();
            },
        ),
        TextField(
            focusNode: password.focusNode,
            controller: password.controller,
            decoration: new InputDecoration(
              errorText: password.error,
            ),
            onSubmitted: (_) {
              //request the submit button node
              form.submitFocusNode.requestFocus();
            },
        ),
        ElevatedButton(
            focusNode: form.submitFocusNode,
            onPressed: (){
                if(form.validate()){
                    _submit();
                }
            },
            child: Text('Submit'),
        )
    ],
  ),
).listenTo(form),
```
- We only use `TextField` widgets, no need to use` TextFormField`
- To validate all fields, use: `form.validate()`
- To reset all fields to their initial values, use: `form.reset()`
- To check that all fields are valid, use `form.isValid`
- Each `InjectedTextEditing` has an associated` FocusNode`.
- The `InjectedForm`  is associated with a FocusNote to be used in the submit button.
- All `TextEditingControllers` and `FocusNotes` are automatically disposed of when they are no longer in use.
