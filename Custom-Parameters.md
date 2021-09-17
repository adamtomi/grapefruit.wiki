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
- String *(Single, `@Quotable`, `@Greedy`; you can find out more about the latter two by clicking [here](https://github.com/HgeX/grapefruit/wiki/Parameter-Modifiers))*

Both primitives and their object counterparts are supported.

## Creating Custom Resolvers
So now that you've seen the list of builtin resolvers, you're probably thinking about adding your own ones. Let me give you a simple example.
```java
public final class MyMessageKeys {
    /* The message could be something like this: "Could not find user with name '{name}'." */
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
Every time a string has to be transformed into an object the corresponding resolver's `resolve` function is called. It either successfully converts the string or throws a `ParameterResolutionException` indicating that the given argument isn't correct.

Some platforms support listing suggestions (Minecraft would be a great example of that) while the user is typing the command; this feature makes using commands much more seamless. `ParameterResolver#listSuggestions` is in charge of collecting all the possible options and returning it as a list. There is no need to filter the to-be-returned options here, the dispatcher will do that for you.

Resolvers have a third method, called `suggestionsNeedValidation`. This method determines whether arguments should be validated before returing suggestions for it. By default this method returns true, and in most cases you shouldn't override it to make it return false.

## Registering Custom Resolvers
The only item left on your TODO list is to register your resolver.
```java
final UserManager userManager = //...
final CommandDispatcher<CommandSource> dispatcher = //...
dispatcher.resolvers().registerResolver(new UserResolver(userManager));
```

Please note that you need to register every custom resolver BEFORE registering any commands, otherwise you'll see lots of errors popping up. 

## Named Resolvers
Let's say you have two or more resolvers for the same type of argument and you need to differentiate between them. If you're in such a situation, first of all you might want to reconsider if you really need more resolvers. If the answer is yes, then here's the solution.
```java
final UserManager userManager = //...
final CommandDispatcher<CommandSource> dispatcher = //...
final ResolverRegistry<CommandSource> resolverRegistry = dispatcher.resolvers();
resolverRegistry.registerResolver(new UserResolver(userManager));
resolverRegistry.registerNamedResolver("other-user-resolver", new OtherUserResolver(userManager));
```

Now you have two different user resolvers. You can specify which one you wish to use by annotating the desired parameter with `@Resolver`. If the annotation is missing, the default resolver will be used.
```java
@CommandDefinition(route = "demo")
public void onCommand(final @Source CommandSource source,
                      final User user,
                      final @Resolver("other-user-resolver") User otherUser) {}
```