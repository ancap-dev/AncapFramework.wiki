CommandAPI - API для обработки пользовательских команд в Minecraft.

**Преимущества перед API из Bukkit Framework**

* Полная асинхронность _(при использовании реализации API в виде AncapPlugin)_
* Более полная реализация фич из Minecraft Command API (например, такие фичи как чат-превью и цветные подсказки)
* Богатый инструментарий для создания высоконагруженных обработчиков команд
* Возможность обработки команд в декларативном стиле 

# Пример кода
**Как выглядит обработка команд с Bukkit'ом...**

```java
    @Override
    public boolean onCommand(CommandSender sender, Command command, String alias, String[] arguments) {
        if (arguments.length == 0) {
            sender.sendMessage(LAPI.localized(AncapPlugin.MESSAGE_DOMAIN+"enter-language", sender.getName()));
            return true;
        }
        if (arguments[0].equals("set")) {
            if (arguments.length < 2) {
                Event event = new NotEnoughArgsEvent(sender, 1);
                Bukkit.getPluginManager().callEvent(event);
            }
            Event event = new LanguageChangeEvent(sender, arguments[1]);
            Bukkit.getPluginManager().callEvent(event);
        }
    }

    @Override
    public List<String> onTabComplete(CommandSender sender, Command command, String alias, String[] arguments) {
        if (arguments.length == 0) {
            return List.of("set");
        }
        if (arguments[0].equals("set")) {
            return List.of(
                    "ru", 
                    "en", 
                    "uk"
            );
        }
        return Collections.emptyList();
    }
```

**И как бы это написали с CommandAPI от AncapFramework...**

```java
    public LanguageCommandExecutor() {
            super(
                    new CommandDelegator(
                            new Raw(
                                    new Adviser(sender -> LAPI.localized(AncapPlugin.MESSAGE_DOMAIN+"enter-language", sender.getName()))
                            ),
                            new SubCommand(
                                    new StringDelegatePattern("set"),
                                    new FiniteCommandTarget(
                                            new SingleArgumenter(LanguageChangeEvent :: new),
                                            write -> write.getSpeaker().sendTabs(List.of(
                                                    "ru",
                                                    "en",
                                                    "uk"
                                            ))
                                    )
                            )
                    )
            );
    }
```

# Регистрация команд

Регистрируются команды через AncapPluginAPI через метод `this.registerExecutor(String commandName, CommandOperator operator)` у наследника AncapPlugin.

Обязательно все команды должны быть прописаны в ancapplugin.yml:

```yaml
    commands:
      list:
        - language
      aliases:
        language:
          - lang
```

(aliases не обязательно прописывать)

# Особенности реализации CommandAPI в AncapPlugin
AncapPlugin создаёт новый поток для обработки каждой новой команды. 

Можно беспрепятственно создавать длительные запросы к удалённой БД и не боятся, что всё зависнет. Реализовано это с помощью обработки пакетов игроков, обрабатываются пакеты также асинхронно.

Также все объекты, передаваемые реализацией, можно безопасно перемещать между потоками. Все они потокобезопасные.

Из-за особенностей Bukkit'a, кроме ancapplugin.yml, **команды также должны быть зарегистрированы в plugin.yml**, иначе невозможно будет произвести автодополнение команды.