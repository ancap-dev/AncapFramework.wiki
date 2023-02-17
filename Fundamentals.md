After registering commands in ancapplugin.yml, they can be handled in several ways from the AncapPlugin descendant.

The first is to register them directly with the method:
```java
this.registerCommandExecutor("language", new LanguageCommandOperator());
```

The second is more declarative, allowing AncapPlugin to register everything by itself - [[Autoregistration]].