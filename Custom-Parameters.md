## What Are Parameter Resolvers?
When a user enters a command they enter basically an array of strings. Some of them are literal arguments whilst others need to be transformed into objects. Parameter resolvers are responsible for doing this transformation as well as providing a list of possible options that can be suggested for the user.

## Builtin Resolvers
Grapefruit comes with a couple of builtin resolvers, however you'll most likely want to create your own resolvers that better suit your needs. Here is the list of the default resolvers:
- Boolean
- Byte
- Short
- Integer
- Float
- Double
- Long
- String *(Single, `@Quotable`, `@Greedy`; you can find out more about the latter two by clicking [here](https://github.com/HgeX/grapefruit/wiki/Custom-Modifiers))*

Both primitives and their object counterparts are supported.

## Creating Custom Resolvers
So now that you've seen the list of builtin resolvers, you're probably thinking about adding your own ones. Let me give you a simple example.
```java
public final class MyMessageKeys {
    public static final MessageKey USER_NOT_FOUND = MessageKey.of("parameter.user-not-found");

    private MyMessageKeys() {}
}
```

Imagine that we have a `UserManager` class which stores users mapped to their names. Writing a custom resolver to retrieve users is really simple.
```java
public class UserResolver extends AbstractParamterResolver<CommandSource, User> {
    private final UserManager userManager;

    public UserResolver(final @NotNull UserManager userManager) {
        super(TypeToken.get(User.class));
        this.userManager = requireNonNull(userManager, "userManager cannot be null");
    }

    @Override
    public @NotNull User resolve(final @NotNull CommandSource source,
                                 final @NotNull Queue<CommandArgument> args,
                                 final @NotNull CommandParameter param) throws ParameterResolutionException {
        final String rawInput = args.element().rawArg();
        return this.userManager.findUser(rawInput)
                .orElseThrow(() -> new ParameterResolutionException(Message.of(
                        MyMessageKeys.USER_NOT_FOUND,
                        Template.of("{name}", rawInput)
                ), param));
    }

    @Override
    public @NotNull List<String> listSuggestions(final @NotNull CommandSource source,
                                                 final @NotNull String currentArg,
                                                 final @NotNull CommandParameter param) {
        return this.userManager.getKnownUsers()
                .stream()
                .map(User::getName)
                .toList();
    }
}
```