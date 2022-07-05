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