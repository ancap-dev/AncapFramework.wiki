DatabaseAPI - API для работы с базами данных.

## Описание
DatabaseAPI предоставляет возможность в несколько строк подключить ваш плагин к базе данных - SQL или на основе конфигов Bukkit (не рекомендуется использовать, оставлено для сохранения обратной совместимости с легаси кодом). Что примечательно - вам внутри кода вообще не нужно заботиться о том, что это за база данных - все подключения к базам данных полностью настраиваются в config.yml у AncapPlugin.

## Начало работы

Примерно так выглядит подключение к базе данных:

```java
private SQLDatabase database; // SQLDatabase предоставляет несколько способов доступа к базе данных, в том числе через голый Connection из JDBC и через ORMLite

private void loadDatabase() {
    this.database = new DatabaseFromConfig(
            this, // JavaPlugin
            AncapPluginConfig.loaded().getDatabaseConnectionSection(), // Здесь ConfigurationSection с настройками соединения, о нём ниже
    ).load().provider();
}
```

После соединения можно как угодно работать с SQLDatabase, в том числе использовать добавленный в него ORMLite для хранения ваших данных.

## Настройка соединения
DatabaseAPI умеет читать настройки соединения с базой данных в следующем стандарте в .yml файлах:


```yaml
connection:
  # тип базы данных - из доступных (смотреть [[Типы баз данных]])
  type: sqlite
  remote:
    host: "127.0.0.1"
    name: "ancap-plugin-database"
    user: "ancap-plugin-user"
    password: "qwerty"
    port: 3306
  file:
    name: "langs.db"
```

Из примера выше, чтобы лоадер прочитал настройки, ему надо передать конфигурационную секцию, названную connection в .yml файле выше. То есть для конкретного примера выше - из корневой ConfigurationSection вызвать section.getConfigurationSection("connection").

## База данных из конфига

Настраивается ещё проще, чем SQL база данных, и делается это через билдер ConfigurationDatabase.builder(). Можно настроить частоту автосейва и файл, в котором будет записана база данных. Также есть возможность не создавать самостоятельно файл для базы данных, а сказать фреймворку создать его за тебя - в таком случае тебе надо будет передать только объект твоего плагина (JavaPlugin).

Вот пример:

```java
AncapPay.DATABASE = ConfigurationDatabase.builder()
    .autoSave(10)
    .plugin(this)
    .build();
```