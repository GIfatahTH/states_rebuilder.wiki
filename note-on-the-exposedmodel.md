## Note on the exposedModel
`StateBuilder<T>`, `WhenRebuilder<T>` and `OnSetStateListener<T>` observer widgets can be set to observer many observable reactive models. The exposed model instance depends on the generic parameter `T`.
ex:
```dart
//first case : observe parameter is defined
StateBuilder<ModelA>(
  observe : ()=> RM.create<ModelA>(ModelA()), //dart can infer the type
  observeMany : [() => RM.create(ModelB()), ()=> RM.create(ModelC())],
  builder:(context, exposedModel){
    //exposedModel is an instance of the model defined in observer parameter.
    exposedModel is ReactiveModel<ModelA> == true;
  }
)
//second case : observe parameter is not defined             
StateBuilder<ModelA>(// generic model is ModelA
  //Dart can not infer types in observeMany. You have to provide them
  observeMany : [() => RM.create<ModelA>(ModelA()), ()=> RM.create<ModelB>(ModelB())],
  builder:(context, exposedModel){
    //exposedModel is an instance of ReactiveModel<ModelA>.
    exposedModel is ReactiveModel<ModelA> == true;
  }
)
//Third case : observe parameter is not defined       
StateBuilder<ModelB>(// generic model is ModelB
  observeMany : [() => modelA, () => modelB],
  builder:(context, exposedModel){
    //exposedModel is an instance of ReactiveModel<ModelB>.
    exposedModel is ReactiveModel<ModelB> == true;

  }
)
//Fourth case : observe parameter is not defined       
StateBuilder( //generic model is dynamic
  observeMany : [() => modelA, ()=>  modelB],
  builder:(context, exposedModel){
    //exposedModel is dynamic and it will change over time to hold the instance of model that emits a notification.
    
    //If modelA emits a notification the exposedModel == ReactiveModel<ModelA>.
    //Wheres if modelB emits a notification the exposedModel == ReactiveModel<ModelB>.
  }
)
```

To get other non exposed models, we can use a ReactiveModel key.


```dart
final rmKey = RMKey();
//
.
.
.
//
StateBuilder<Foo>(
    observeMany : [()=> RM.create(Foo()), RM.create<String>('string 1'), RM.create<String>('string 2')],
    rmKey : rmKey,
    builder : (context, fooRM){
        //the exposed reactive model of type Foo.
        assert(fooRM.state is Foo);
        //We can get the foo instance using rmKey
        assert(rmKey.get<Foo>().state is Foo);
        //What about the String we have two.
        //By default we get the first instance
        assert(rmKey.get<String>().state == 'string 1');
        //equivalently we can :
        assert(rmKey.get<String>(0).state == 'string 1');
        //To get the second instance we use 
        assert(rmKey.get<String>(1).state == 'string 2');
    }
)
```
