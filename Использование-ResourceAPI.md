ResouceAPI - способ работать с ресурсами разных версий. ResourceAPI позволяет подгружать и переносить значения в конфиге. С ResourceAPI пользователям вашего плагина больше никогда не придётся пересоздавать конфиги и вручную всё перезаполнять заново!

## Базовое

ResourceAPI уже интегрирован в AncapPluginAPI, и, при получении конфига через this.getConfiguration из наследника AncapPlugin вам предоставляется конфиг, обработанный ResourceAPI. От вас остаётся только заполнить value-transfer-map.yml:

```yaml
main-domain:
  test-config.yml:
    2: # версия, на которую производится перенос
      - "test-relocated:test.relocated" # старый путь : новый путь
      - "test-empty-relocated:test.empty-relocated"
      - "test-incorrect.relocation:test-incorrect-relocation"
custom:
  LanguageAPI: # Локали здесь заполняются, один трансфер мап сразу для всех локалей
      2:
        - "ru.ancap.framework.messages.not-enough-args:ru.ancap.framework.messages.not-enough-arguments"
```

и добавить в ваш конфиг поле с версией. Для обычного конфига это поле ```config-version```, для локалей от LanguageAPI - ```version```:

```yaml
config-version: 1
```


## Расширенное
Вот так можно самостоятельно создать свой собственный домен/подготовщик ресурсов:

```java
private final Cache<FileConfiguration> configCache = new Cache<>(1_000_000_000);
    
protected ConfigurationSection getConfiguration(String fileName) {
    return this.configCache.get(() -> this.newResourceSource(FileConfigurationPreparator.resolveConflicts(
    (version) -> this.valueTransferMap() /* из наследника AncapPlugin */ != null ? 
        BuiltTransferMap.makeFor(this.valueTransferMap().getConfigurationSection("main-domain."+fileName), version) :
        BuiltTransferMap.EMPTY,
            "config-version"
    )).getResource(fileName));
}
```