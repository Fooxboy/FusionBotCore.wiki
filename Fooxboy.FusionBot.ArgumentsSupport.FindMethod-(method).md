``` csharp
public static object FindMethod(List<object> arguments, string @namespace, MessageVK msg, object data, Assembly assembly)
```
# Аргументы
* **List<object> arguments** - аргументы, которые должны быть в атрибуте, на которые реагирует команда.
* **string  namespace** - неймспейс, в котором необходимо искать нужный метод с атрибутом
* **MessageVK msg** - экземпляр сообщения.
* **object data** - дополнительная информация.
* **Assembly assembly** - экземпляр сборки.

# Примеры использования