In this example, we'll see another approach to localize our application, emphasizing the handling of plurals.

Let's define the abstract class I18n
```dart
abstract class I18n {
  final counter_app = 'Counter app';

  //use a function to return the desired string
  String you_have_pushed_the_button_$num_times(int num) =>
      'You have pushed the button $num time${_plural(num)}';

  //helper method that returns "s" when the number is greater than 1.
  //The english rule is simple.
  String _plural(int num) => num < 2 ? '' : 's';
}
```

The implementations of the I18n are the languages we want to support.
```dart
class En_US extends I18n {}

class Ar_DZ extends I18n {
  final counter_app = 'تطبيق العداد';

  //Arabic plural rule is more complex
  String you_have_pushed_the_button_$num_times(int num) {
    if (num < 2) {
      return 'لقد قمت بالضغط على الزر $num مرة';
    }
    if (num < 3) {
      return 'لقد قمت بالضغط على الزر $num مرتان';
    }
    if (num < 11) {
      return 'لقد قمت بالضغط على الزر $num مرات';
    }
    // > 10
    return 'لقد قمت بالضغط على الزر $num مرة';
  }
}
```

and finally we define a support language map:

```dart
final Map<Locale, I18n> supportedLocalesMap = {
  Locale('en', 'US'): En_US(),
  Locale('ar', 'DZ'): Ar_DZ(),
};
```

In the future, to add another language, all we have to do is to implement the abstract class `I18n` and add the new locale to `supportedLocalesMap`.

## Stored locale:
We assume that the user can manually change the locale, and the choice is cached using a local storage library (`SharedPreferences` for example) so that when the user starts the app, the app uses the cached locale.
The user can choose from the following language settings:

- System language
- English
- Arabic

Here we are supposing that we are getting the stored locale.
When the stored language is null, the system default language will be used

```dart
Locale _storedLocale = null;
```

## Injection
```dart

final currentLocale = RM.inject<Locale>(
  //return the stored locale or if null return the system locale
  () => _storedLocale ?? WidgetsBinding.instance.window.locales.first,
  //Each time the currentLocale is changed, we refresh the i18n so it load the
  //right json file.
  onData: (_) => i18n.refresh(),
);

final Injected<I18n> i18n = RM.inject<I18n>(() {
  //Here we want to be more precise in our decision.

  //First priority is to return the exact locale (languageCode and countryCode)
  for (final localeEntry in supportedLocalesMap.entries) {
    if (localeEntry.key == currentLocale.state) {
      return localeEntry.value;
    }
  }

  //If there is no exact local we look for matching the languageCode only
  for (final localeEntry in supportedLocalesMap.entries) {
    if (localeEntry.key.languageCode == currentLocale.state.languageCode) {
      return localeEntry.value;
    }
  }

  //The there is not locale with the same languageCode, we return the default locale
  return En_US();
});

//Inject the counter model
final counter = RM.inject(() => 0);

```




## The UI

```dart
//use for test
Locale _localeFromTheApp;

class LocalizationsApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return StateWithMixinBuilder.widgetsBindingObserver(
      observeMany: [() => currentLocale.getRM, () => i18n.getRM],
      didChangeLocales: (_, __) {
        //when didChangeLocales is invoked,
        //we refresh the currentLocale and the i18n
        //It is only when they change that the widget will rebuild
        currentLocale.refresh();
        i18n.refresh();
      },
      builder: (_, __) {

        return MaterialApp(
          locale: currentLocale.state,
          // List all of the app's supported locales here
          supportedLocales: supportedLocalesMap.keys.toList(),
          localizationsDelegates: [
            GlobalMaterialLocalizations.delegate,
            GlobalWidgetsLocalizations.delegate,
          ],
          home: Builder(
            builder: (context) {
              // get the app used locale
              _localeFromTheApp = Localizations.localeOf(context);
              return Column(
                children: [
                  Text(i18n.state.counter_app),
                  counter.rebuilder(
                    () => Text(
                      i18n.state.you_have_pushed_the_button_$num_times(
                        counter.state,
                      ),
                    ),
                  ),
                ],
              );
            },
          ),
        );
      },
    );
  }
}

```

## Test

```dart
void main() {
  setUp(() {
    _localeFromTheApp = null;
    _storedLocale = null;
  });

  testWidgets('No stored locale, use the system locale (en_US)',
      (tester) async {
    await tester.pumpWidget(LocalizationsApp());
    expect(_localeFromTheApp, Locale('en', 'US'));
    expect(find.text('Counter app'), findsOneWidget);
    expect(find.text('You have pushed the button 0 time'), findsOneWidget);
    //
    counter.state++;
    await tester.pump();
    expect(find.text('You have pushed the button 1 time'), findsOneWidget);
    //
    counter.state++;
    await tester.pump();
    expect(find.text('You have pushed the button 2 times'), findsOneWidget);
  });

  testWidgets('stored locale is arabic', (tester) async {
    _storedLocale = Locale('ar', 'DZ');
    await tester.pumpWidget(LocalizationsApp());
    expect(_localeFromTheApp, Locale('ar', 'DZ'));
    expect(find.text('تطبيق العداد'), findsOneWidget);
    expect(find.text('لقد قمت بالضغط على الزر 0 مرة'), findsOneWidget);
    //
    counter.state++;
    await tester.pump();
    expect(find.text('لقد قمت بالضغط على الزر 1 مرة'), findsOneWidget);
    //
    counter.state++;
    await tester.pump();
    expect(find.text('لقد قمت بالضغط على الزر 2 مرتان'), findsOneWidget);
    counter.state++;
    await tester.pump();
    expect(find.text('لقد قمت بالضغط على الزر 3 مرات'), findsOneWidget);

    counter.state = 11;
    await tester.pump();
    expect(find.text('لقد قمت بالضغط على الزر 11 مرة'), findsOneWidget);
  });
```



Here you find the full operational test ([link](https://github.com/GIfatahTH/states_rebuilder/tree/master/states_rebuilder_package/test/injected_a_to_z/16-localizations_with_plurals_and_formula_test.dart))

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
