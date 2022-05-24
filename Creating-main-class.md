Generally, plugin for AncapFramework created exactly the same, as a plugin for BukkitFramework, with the exception of some differents..

Here's the main class of plugin, created on AncapFramework. Note that in the method onEnable() called onEnable() from superclass. If not called, there will be errors.

    public final class AncapLibrary extends AncapPlugin {
    
        @Override
        public void onEnable() {
            super.onEnable();
            this.linkageConfiguration();
            this.loadCustomEvents();
            this.enableAncap();
            this.finishLoading();
    
        }
    }

After declaring the main class, you will be asked to fill in two methods:

        @Override
        protected abstract List<Listener> getListeners();
        @Override
        protected abstract List<CommandExecutor> getExecutors();

These, as is clear from the signature, are methods that return all event listeners in the plugin and all CommandExecutors of the plugin. It is most convenient to put the declaration of listeners and command handlers in the final lists, and return them in methods, like this:

        private final List<CommandExecutor> executors = new ArrayList<>(Arrays.asList(`
                new LibraryTestExecutor("run-framework-test", this)`
        ));

        private final List<Listener> listeners = new ArrayList<>(Arrays.asList(`
                new ProtectListener(),
                new SelfDestructListener(),
                new ExplodeListener(),
                new VillagerHealListener(),
                new BlockClickListener(),
                new AncapTimerEventListener()
        ));

        @Override
        protected List<Listener> getListeners() {
            return this.listeners;
        }

        @Override
        protected List<CommandExecutor> getExecutors() {
            return this.executors;
        }

By declaring the main from AncapPlugin, you open up a huge number of convenient methods available from superclasses. See for yourself in the IDE!
We will talk in more detail about the open possibilities in the Configuration section.