DatabaseAPI - API для работы с базами данных.

## Описание
DatabaseAPI предоставляет возможность в несколько строк подключить ваш плагин к SQL базе данных. Что примечательно - вам вообще не нужно заботиться о том, что это за база данных - все подключения к базам данных полностью настраиваются в config.yml у AncapPlugin.

## Начало работы

Примерно так выглядит подключение к базе данных:

```java
    private ConnectionProvider connectionProvider; // ConnectionProvider предоставляет Connection для работы с БД

    private void loadDatabase() {
        this.connectionProvider = new ConfigDatabaseLoader(
                 this, // JavaPlugin
                 this.getAncap().getGlobalDatabaseProperties(), // AncapPlugin имплементирует это API и предоставляет сюда настройки из своего config.yml
                 AncapPluginConfig.loaded().getDatabaseConnectionSection(), // Здесь ConfigurationSection с настройками соединения, о нём ниже
                 (context) -> { // Запрос, который выполняется при первом подключении к базе данных
                     String sql = """
                                  CREATE TABLE Languages (
                                  name VARCHAR(32) PRIMARY KEY,
                                  language_code VARCHAR(8) 
                                  );
                                  """;
                     try (PreparedStatement statement = context.connection().prepareStatement(sql)) {
                         statement.execute();
                     } catch (SQLException e) {
                         throw new RuntimeException(e);
                     }
                 }
        ).load().provider();
    }
```

После соединения можно как угодно работать с ConnectionProvider.

## Настройка соединения
DatabaseAPI умеет читать настройки соединения с базой данных в следующем стандарте в .yml файлах:


```yaml
    connection:
      # тип базы данных - из тех, что прописаны в настройках AncapPlugin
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