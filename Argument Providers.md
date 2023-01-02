The `ArgumentProvider` is used to get the objects required to run the method of a command using reflection. It is divided in two types: `StarboxExtraArgumentProvider` and `StarboxArgumentProvider`. Each module will extend the interfaces from `core` to match the `CommandContext`, this, to have consistency when registering.

For the examples below we will use the next class:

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

# How are arguments differenciated in a command?

When the parameter does not have either `@Required` or `@Free` it will be considered as an `ExtraArgument`, this means that to provide it you will need to use the `StarboxExtraArgumentProvider` interface.

When the parameter has either `@Required` or `@Free` it will be considered as an `Argument`, this means that to provide it you will need to use the `StarboxArgumentProvider` interface.

We need to create a command where the `Person` is the one that executes the command, therefore, no extra input is required; next, we need some text, and finally, we need a number of times to repeat the text.

Example:
```
public class Test {
    @Command(
        ...
    )
    public void test(Person person, @Required(name = "text") String text, @Free(name = "times") times) {
        ...
    }
}
```

* `person` -> ExtraArgument -> StarboxExtraArgumentProvider
* `text` -> Argument -> StarboxArgumentProvider
* `times` -> Argument -> StarboxArgumentProvider

# Declaring the provider

## StarboxExtraArgumentProvider

We need to declare the class and implement `StarboxExtraArgumentProvider` or the one provided by the module:

* Bukkit -> BukkitExtraArgumentProvider
* Bungee -> BungeeExtraArgumentProvider
* JDA -> JDAExtraArgumentProvider

Example:
```java
public class PersonProvider<T extend CommandContext> implements StarboxExtraArgumentProvider<Person, T> {
    ...
}
```

## StarboxArgumentProvider

We need to declare the class and implement `StarboxArgumentProvider` or the one provided by the module:

* Bukkit -> BukkitArgumentProvider
* Bungee -> BungeeArgumentProvider
* JDA -> JDAArgumentProvider

Example:
```java
public class PersonProvider<T extend CommandContext> implements StarboxArgumentProvider<Person, T> {
    ...
}
```

You could also declare both interfaces in a single class if you want to provide both types of arguments.

Example:
```java
public class PersonProvider<T extend CommandContext> implements StarboxExtraArgumentProvider<Person, T>, StarboxArgumentProvider<Person, T> {
    ...
}
```

# Creating the provider

## For both types

We override the method `getClazz` to allow the method `provides` to check if the class is the same as the one we want to provide:

Example:
```java
@Override
public Class<Person> getClazz() {
    return Person.class;
}
```
You can also override `provides` method in special cases like it was done with primitve classes:

Example:
```java
@Override
public boolean provides(Class<?> clazz) {
    return clazz == Double.class || clazz == double.class;
}
```

## StarboxExtraArgumentProvider

We can override the method `getObject` with the logic to get the object from the context:

Example:
```java
@Override
public Person getObject(CommandContext context) {
    // As if CommandContext#getSender returned the Person, for example,
    // in Bukkit, it will be the Player object
    return context.getSender();
}
```

## StarboxArgumentProvider

We can override the method `fromString` with the logic to get the object from the context:

Example:
```java
@Override
public Person fromString(CommandContext context, String string) {
    return getPersonFromName(string);
}

public Person getPersonFromName(String name) {
    // Logic to get the person from the name
}
```

# Do not return null

The methods `getObject` and `fromString` do not allow to return a null value, in case that the object is not found, you can throw the exception `ArgumentProviderException`:

Example:
```java
@Override
public Person fromString(CommandContext context, String string) {
    Person person = getPersonFromName(string);
    if (person == null) {
        throw new ArgumentProviderException("Person not found");
    }
    return person;
}
```