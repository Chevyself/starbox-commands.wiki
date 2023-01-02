This commands are methods that have the annotation `@Command` each module has it but each may have some differences. The annotation has the following fields:

* `aliases`: The aliases of the command, the first one is the main one or the name.
* `description`: The description of the command, keep it very short.
* `options`: This are [flags](./flags) that can be used in the command, they are used to specify options for the command.
* `include`: The middlewares that should be used for this command.
* `exclude`: The global middlewares that should not be used for this command.
* `cooldown`: An amount of time that the users may wait before using the command again.

# Unique fields

## Bukkit and Bungee

* `permission`: The permission that the sender needs to have to use the command.
* `async`: Whether the command should be executed [asynchronously](https://bukkit.fandom.com/wiki/Scheduler_Programming).

## JDA

* `map`: It is a map for custom settings of the command. May be useful if you want to implement custom Middlewares or features.

# Declare a command

To declare a command you need to create a method with the annotation `@Command`. 

Example:
```java
@Command(
    aliases = "test",
    description = "This is a test command"
)
```

Remember that you can use any of the fields mentioned above. The only required field is `aliases`.

# Command arguments

Arguments are the parameters of the command, they are used to specify the data that the command will use.

Remember that the classes that are used as arguments must have an `ArgumentProvider` and it must be registered in the [ProvidersRegistry](./Providers-Registry)

## Required

Required arguments are declared using the `@Argument` annotation. The annotation has the following fields:

* `name`: The name of the argument, it is used to display the usage of the command.
* `description`: The description of the argument, it is used to display the usage of the command.
* `suggestions`: The suggestions for the argument, it is used to display the usage of the command.

If this argument is not present in the command the command will not be executed.

Example:
```java
@Command(
    ...
)
public void testCommand(@Argument(name = "name") String name) {
    // Logic
}
```

## Optional

Optional arguments are declared using the `@Free` annotation. The annotation has the following fields:

* `name`: The name of the argument, it is used to display the usage of the command.
* `description`: The description of the argument, it is used to display the usage of the command.
* `suggestions`: The suggestions for the argument, it is used to display the usage of the command.

If this argument is not present in the command the command will be executed with the default value which is the first suggestion, if there's no suggestions a null value will be used, remember that if the argument requires a primitive and the value is null an error may be thrown.

Example:
```java
@Command(
    ...
)
public void testCommand(@Free(name = "age", suggestions = {"0"}) int age) {
    // Logic
}
```

## Extra

This kind of argument does not require an annotation or user input. It will be given by the context of the command.

Remember to have its `ExtraArgumentProvider` registered in the [ProvidersRegistry](./Providers-Registry)

Example:
```java
@Command(
    ...
)
public void testCommand(CommandSender sender) {
    // Logic
}
```

# Parent command

When a command has the `@Parent` annotation it means that it is a parent command, it will be used to group other commands, the grouped commands are the ones that are declared in the same class. This annotation does not have fields. If there's two methods with the annotation the first one will be used.

Example:
```java
@Command(
    ...
)
@Parent
public void testCommand() {
    // Logic
}
```

# Parsing the command

You can parse the command with the command manager:

Example:
```java
List<AnnotatedCommand> commands = commandManager.parseCommand(new MyCommands());
```

This may be usefull when you extended the command interface and you want to add those as children.

Example:
```java
StarboxCommand command = ...;
command.addChildren(commands);
```

Or if you want to add the commands to the command manager:

Example:
```java
commandManager.registerAll(commands);
```

You can directly parse and register the commands with the command manager:

Example:
```java
// A single command
commandManager.parseAndRegister(new MyCommands());
// Many commands
commandManager.parseAndRegister(new MyCommands(), new MyOtherCommands());
```

# Returns

You can either return `void` or `StarboxResult`. This is useful if you want to return a message to the sender, when you return void the result is handled as null.

If you would return a message in a `Bukkit` command:

Example:
```java
@Command(
    ...
)
public BukkitResult testCommand() {
    return Result.of("This is a message");
}
```

# Tab complete

In `Bukkit` and `Bungee` commands have a tab complete method, this is used to suggest the arguments of the command, the suggestions are provided using reflection with the help of the `ArgumentProvider`(s), you can implement your own tab complete suggestions using:

* Bukkit -> BukkitArgumentProvider
* Bungee -> BungeeArgumentProvider