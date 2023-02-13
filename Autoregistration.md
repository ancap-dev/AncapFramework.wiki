AncapPlugin gives you the ability to register integrators in a declarative style:

```java
@Getter
private private final Map<String, CommandOperator> executors = Map.of(
    "language", new LanguageCommandOperator(),
    "foo", new FooOperator(),
    "bar", new BarOperator(),
    "baz", "new BazOperator()
);

@Getter
private final List<Listener> listeners = List.of(
    new OchkoListener(),
    new PuniaListener(,)
);
```

By default, integrators are automatically registered before `onEnable()` of your plugin. If you don't want to see this behavior - add the following setting to ancapplugin.yml:

```yaml
auto-register-stage:
  command-executors: MANUAL
  listeners: MANUAL
```

and call `this.registerIntegrators()` whenever you want.