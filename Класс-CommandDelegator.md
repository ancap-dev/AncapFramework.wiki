**CommandDelegator** - это, как понятно из названия, оператор команды, который будет в зависимости от суб-команды передавать обработку куда-то. 

Примерно так можно добавить субкоманды в вашу команду:

```java
public class FooExecutor extends CommandTarget {

    public FooExecutor() {
        super(
                new CommandDelegator(
                        new SubCommand(
                                new StringDelegatePattern( /* основной аргумент */ "foo",  /* алиасы */ "foo1", "foo2"),
                                new CommandDelegator( /* code */)
                        ),
                        new SubCommand(
                                new StringDelegatePattern("bar", "baz"),
                                new Arguments(/* code */)
                        ),
                        new SubCommand(
                                new StringDelegatePattern("ochko"),
                                new Advicer(/* code */)
                        ),
                )
        );
    }
}