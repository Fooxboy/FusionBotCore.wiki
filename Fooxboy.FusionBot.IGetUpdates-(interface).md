``` csharp
public interface IGetUpdates
```

# Описание
Интерфейс от когорого наследуется реализация получения обновлений от сервера ВКонтакте. По желанию  Вы сами можете сделать свою реализацию и передать боту. Он будет использовать её.
# Свойства
* `void Start(object token, long GroupId)` - Начало работы получения обновлений `object token` - токен сообщества, `long GroupId` - индентификатор сообщества.
* `void Stop()` - Остановка получения обновлений и очистка ресурсов.

# События
* `event Delegates.NewMessage MessageNewEvent` - вызывается при получении нового сообщения.
* `event Delegates.NewMessage MessageReplyEvent` - вызывается при получении нового ответа.
* `event Delegates.NewMessage MessageEditEvent` - вызывается при изменении уже полученного сообщения.
* `event Delegates.MessageAllowOrDeny MessageAllowEvent` - вызывается, когда пользователь разрешить писать сообщесвтву в личные сообщения.
* `event Delegates.MessageAllowOrDeny MessageDenyEvent` - вызывается, когда пользователь запретил писать сообществу в личные сообщения.

# Примеры