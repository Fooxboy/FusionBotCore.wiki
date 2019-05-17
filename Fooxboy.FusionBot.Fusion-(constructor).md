``` csharp
Fusion(IGetUpdates upd, IFusionCommand notCommand, IFusionSendMessage sendMessage, bool fullLog = true, bool logJson = false)
```
# Аргументы
* **IGetUpdates upd** - Реализация интерфейса [IGetUpdates](в), который необходим для получения обновлений от сервера ВКонтакте.
* **IFusionCommand notCommand** - Реализация интерфейса [IFusionCommand](аа), отвечающего за команду, которая выполняется, если пользователь ввел неверную команду.
* **IFusionSendMessage sendMessage** - Реализация интерфейса [IFusionSendMessage](в), который необходим для отправки сообщения пользователю.
* **bool fullLog**  - Выводить ли на экран полный лог событий.
* **bool logJson** - Выводить ли на экран лог Json ответов и запросов.

# Примеры