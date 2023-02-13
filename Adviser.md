Adviser - очень простой CommandOperator, который отправляет игроку всего одно сообщение. Такой небольшой функционал негде больше применить, как для помощи игроку в выполнении команды - от сюда Adviser и получил своё название. 

Adviser может находиться на месте любого CommandDelegator или Arguments. Вот один из способов его создания:

```java
new Adviser(new LAPIMessage(Artifex.class, "command.language.enter-language"))
```

На месте LAPIMessage может быть любой CallableMessage, о которых шла речь в разделе [[Использование CommunicatorAPI]].