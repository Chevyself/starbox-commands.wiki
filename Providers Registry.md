Each module has extended the `ProvidersRegistry` class to add relevant providers for the platform, also including core providers. Remember how to create your own [Argument Providers]().

# Create the registry

If you don't want the default providers you don't need a `MessagesProvider` and could use the empty constructor.

Example:
```java
ProvidersRegistry<> registry = new ProvidersRegistry<>();
```

If you need the default providers you need to pass the `MessagesProvider` in the constructor. You must use the `ProvidersRegistry` of each module to have its individual [default providers](#What-provider-includes-each-module?):

Bukkit example:
```java
ProvidersRegistry<> providersRegistry = new BukkitProvidersRegistry(messagesProvider);
```

Bungee example:
```java
ProvidersRegistry<> providersRegistry = new BungeeProvidersRegistry(messagesProvider);
```

JDA example:
```java
ProvidersRegistry<> providersRegistry = new JDAProvidersRegistry(messagesProvider);
```

# Add your own providers 

Once you have implemented and created your own `ArgumentProvider`(s) you can add them to the registry:

Example:
```java
// Adds a provider
registry.addProvider(provider);
// Adds many providers 
registry.addProviders(provider1, provider2, provider3);
```

You could also add many providers inside a `collection`, please make sure that all providers use the same `CommandContext`:

```java
Collection<ArgumentProvider<?>> providers = ...;
registry.addProviders(providers);
```

# Uses of the registry

Once you have the registry loaded with providers you can get objects from command execution.

For the next examples we may use the next class:

```java
public class Person {
    private final String name;
    private final int age;

    public Person(String name, int age) {
        this.name = name;
        this.age = age;
    }

    public String getName() {
        return name;
    }

    public int getAge() {
        return age;
    }
}
```

You can get all the providers for a class, to match the providers the `ProvidersRegistry#getProviders` method will iterate thru each registered provider and check if it can provide the class, using the method `ArgumentProvider#provides`: 

Example:
```java
List<StarboxContextualProvider<>> list = registry.getProviders(Person.class);
```

For the next methods you are required to pass a `CommandContext` as an argument, you could use a mock context, but it is intended to be used with a real context (inside a command).

You can get an object (expressed as T) from an `ExtraArgumentProvider` using the method `ProvidersRegistry#get(Class<T>, CommandContext)`:

Example:
```java
Person person = registry.get(Person.class, context);
```

You can get an object (expressed as T) matching a `String` from an `ArgumentProvider` using the method `ProvidersRegistry#get(String, Class<T>, CommandContext)`:

Example:
```java
Person person = registry.get("John", Person.class, context);
```

This methods are also available without casting the object in its class:

Example:
```java
Object person = registry.getObject(Person.class, context)
Object person = registry.fromString("John", Person.class, context);
```

# What provider includes each module?

## Core 

* Boolean
* Double
* Duration
* Float
* Integer
* Long 
* String

## Bukkit

* CommandContext
* CommandSender
* Material
* OfflinePlayer
* Player
* ... and core's providers

## Bungee
* CommandContext
* CommandSender
* ProxiedPlayer
* ... and core's providers

## JDA

* CommandContext
* GuildCommand
* Guild
* Member
* Message
* Role
* TextChannel
* User
* ... and core's providers