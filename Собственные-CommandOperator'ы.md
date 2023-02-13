Благодаря грамотному объектно-ориентированному дизайну, возможности CommandAPI не ограничены на предложенных стандартных объектах и методах. Вы всегда можете написать свой CommandOperator. 

CommandOperator - объект, который получает на вход данные о том, что вводит игрок, и на основе этого выполняет какую-то кастомную логику. Практически то же самое, что и стандартный CommandExecutor из Bukkit. Вот два метода, которые вы можете реализовать:

```java
void on(CommandWrite write);
void on(CommandDispatch dispatch);
```

Если подключить CommandOperator непосредственно к центру команд или к какому-нибудь дереву, то эти методы будут вызываться, и туда будут передаваться данные. 

Также вы можете использовать CommandOperator в виде лямбда-выражения в дереве команд, вот так:

```java
new CommandDelegator(
    new Raw(
        new Adviser(new LAPIMessage(Artifex.class, "command.language.enter-language"))
    ),
    new SubCommand(
        new StringDelegatePattern("set"),
        new Arguments(
            List.of(
                new Argument("language", new Self())
            ),
            // вот здесь вот спрятан CommandOperator в виде лямбды. Dispatch - это CommandDispatch.
            dispatch -> Bukkit.getPluginManager().callEvent(
                new LanguageChangeEvent(
                    dispatch.source().sender(), 
                    dispatch.arguments().get("language", String.class)
                )
            )
        )
    )
)
```