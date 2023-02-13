Создание плагина для AncapFramework идентично созданию плагина для Bukkit Framework, за исключением того, что надо наследоваться не от JavaPlugin, а от AncapPlugin.

Следующим образом должен выглядеть основной класс плагина, написанного на AncapFramework. Обратите внимание, что в методе onEnable() вызывается onEnable() от суперкласса.

```java
    public final class AncapLibrary extends AncapPlugin {
    
        @Override
        public void onEnable() {
            super.onEnable();
            // code
        }
    }
```