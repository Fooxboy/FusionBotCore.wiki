``` csharp
public interface IFusionSendMessage
```

# Описание
Интрефейс, который должен содержать реализацию отправки сообщения. Вы можете создать свою реализацию и передать её боту.
# Методы
* `bool SendText(string text, object to,  object keyboard = null, object from = null)` - отправить текст. Аргументы: `string text` - текст сообщения, `object to` - адресат сообщения, `object keyboard` - клавиатура, `object from` - отправитель сообщения.
* `bool SendImage(object image, object to, object keyboard = null, object from = null, object key = null)` - отправить изобращение. Аргументы: `object image` - объект изобращения, `object to` - адресат сообщения, `object keyboard` - клавиатура, `object from` - отправитель сообщения, `object key`- ключ вложения, если отправляется в лс.
* bool SendImageAndText(object image, string text, object to, object keyboard = null, object from = null) - отправить изобращение и текст.  Аргументы: `string text` - текст сообщения, `object to` - адресат сообщения, `object keyboard` - клавиатура, `object from` - отправитель сообщения, `object image` - объект изображения.

# Примеры