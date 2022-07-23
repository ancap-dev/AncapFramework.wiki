Generally, plugin for AncapFramework created exactly the same, as a plugin for BukkitFramework, with the exception of some differents.

Here's the main class of plugin, created on AncapFramework. Note that in the method onEnable() called onEnable() from superclass.

```java
    public final class AncapLibrary extends AncapPlugin {
    
        @Override
        public void onEnable() {
            super.onEnable();
            // code
        }
    }
```