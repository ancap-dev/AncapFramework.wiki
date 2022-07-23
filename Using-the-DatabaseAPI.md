DatabaseAPI is an API for working with databases.

## Description
DatabaseAPI provides the ability to connect your plugin to an SQL database in a few lines. What is noteworthy is that you do not need to care at all about what kind of database it is - all database connections are fully configured in config.yml from AncapPlugin.

## Getting started

This is what a database connection looks like:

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

After the connection, you can work with ConnectionProvider as you like.

## Connection Setup
DatabaseAPI is able to read the database connection settings in the following standard in .yml files:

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

From the example above, in order for the loader to read the settings, it needs to pass the configuration section called connection in the .yml file above. That is, for the specific example above, call section from the root ConfigurationSection.getConfigurationSection("connection").