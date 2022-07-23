WorldIteratorAPI - API для перебора игрового мира. Полезно, например, для сканирования местности.

## Использование
WorldIteratorAPI использует координатную систему из ScalarContainers. То есть, чтобы получить координату точки у локации, надо будет выполнить что-то типа `DiscretePosition#getCoordinate(Axis.Y);`. Если кратко, ScalarContainers - библиотека для единой работы с разномерным дискретным пространством, например 2D или 4D.

Для итерации по миру можно сделать вот так:

```java
    World world = Bukkit.getWorld("world");
    new WorldIterator(
            world,
            world.getChunkAt(-100, -100),
            world.getChunkAt(100, 100)
    ).iterator().forEachRemaining(chunk -> {
        // doing something with every chunk
    });
```