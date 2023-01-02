To make this project very customizable, many of the messages are not hardcoded, instead they are loaded from a `StarboxMessagesProvider` which is a simple interface. This interface is extended as `MessagesProvider` and implemented by each module to add even more messages:

* Bukkit -> BukkitMessagesProvider 
* Bungee -> BungeeMessagesProvider
* JDA -> JDAMessagesProvider

For the next example we will use the `BooleanProvider` you can learn more about providers in the [Providers Registry](./Providers-Registry) section.

When the `String` does not match a boolean we will tell the user using `MessagesProvider#invalidBoolean`:

```java

private MessagesProvider messagesProvider = ...;

@Override
public Boolean fromString(String string) {
    if (string.equalsIgnoreCase("true")) {
      result = true;
    } else if (string.equals("1")) {
      result = true;
    } else if (string.equalsIgnoreCase("false")) {
      result = false;
    } else if (string.equals("0")) {
      result = false;
    } else {
      throw new ArgumentProviderException(this.messagesProvider.invalidBoolean(string, context));
    }
    return result;
}
```