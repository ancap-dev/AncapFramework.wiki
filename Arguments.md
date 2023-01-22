**Arguments** - обработчик команд, который вычленяет аргументы и возвращает их обратно. 

Примерно так можно вытянуть аргументы из команды игрока:

```java
public class BarExecutor extends CommandTarget {

    // пример команды - /bar 50 PUNIA2018

    public BarExecutor() {
        super(
          new Arguments(
            typeNameProvider,
            new Accept(
              new Argument("money-mount", new NumberTransformer())
              new Argument("promocode", new PromocodeTransformer())
              new Argument("foo", new FooTransformer(), /* опционально */ true)
            ),
            dispatch -> {
                Long money = dispatch.arguments().get("money-amount", Long.class);
                PromocodeAPI promocode = dispatch.arguments().get("promocode", PromocodeAPI.class);
                Foo foo = dispatch.arguments().get("foo", Foo.class); // <- null
            }
          )
        );
    }
}

```
В случае, если у обработчика не получится вытянуть аргументы, он сообщит об этом игроку или в консоль, в зависимости от того, чья это вина. Сообщение человек получит то, что было настроено в локалях Artifex.

Вы можете также написать свой Transformer - это легко.