В целом, плагин создаётся точно также, как и плагин на Bukkit, за исключением некоторых отличий.

Вот так выглядит мейн-класс плагина, написанного на AncapFramework. Обратите внимание, что в методе onEnable() вызывается onEnable() от суперкласса. Если не вызвать, будут ошибки.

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

После объявления мейн класса вам будет предложено заполнить два метода:

        @Override
        protected abstract List<Listener> getListeners();
        @Override
        protected abstract List<CommandExecutor> getExecutors();

Это, как понятно по сигнатуре, методы, возвращающие все слушатели ивентов в плагине и все CommandExecutor'ы плагина. Удобнее всего вынести объявление слушателей и обработчиков команд в финальные списки, и в методах возвращать их, вот так:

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

Объявив мейн от AncapPlugin, вам открывается огромное количество удобных методов, доступных через this. Посмотрите сами в IDE!
Более подробно про открытые возможности поговорим в разделе Конфигурация.