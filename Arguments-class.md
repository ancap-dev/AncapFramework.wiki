**Arguments** is a command handler that extracts arguments and returns them back. 

This is roughly how you can extract arguments from a player command:

```java
public class BarExecutor extends CommandTarget {

    // command example - /bar 50 PUNIA2018

    public BarExecutor() {
        super(
          new Arguments(
            new Accept(
              new Argument("money-mount", new NumberExtractor())
              new Argument("promocode", new PromocodeExtractor())
              new Argument("foo", new FooExtractor(), /* optional */ true)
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
In case the handler fails to pull arguments, it will report this to the player or to the console, depending on whose fault it is. The message the person will get is what was configured in Artifex locales.

You can also write your own Extractor - it's easy.