[Flags](https://en.wikipedia.org/wiki/Command-line_interface#Command-line_option) are used to specify options in a command. They are declared using the `@Flag` annotation. The annotation has the following fields:

* `aliases`: The aliases of the flag. Thye first alias is the "name" of the flag and it can be used with two dashes `--`, the other aliases may only be used with one dash `-`.
* `description`: The description of the flag, it is used to display the usage of the command.
* `value`: The default value of the flag. If the flag is not present in the command the command will be executed with the default value.
* `valuable`: If the flag is valuable, it means that it can have a value, if it is not valuable it will be considered as a boolean flag.

# Declaring a flag

To declare a flag use the `options` field in the `@Command` annotation.

Example:
```java
@Command(
    ...
    options = {
        @Flag(
            aliases = {"all", "a"},
            description = "This flag will do something"
        )
    }
)
```

You can declare as many flags as you may need.