Now that you have Grapefruit installed, you can start writing our code. First, you need to create a `CommandDispatcher`. You can do so by using `CommandDispatcherBuilder` which you can acquire by calling `CommandDispatcher#builder`. This method will expect a `TypeToken<YourCommandSourceType>` object.

```java
public class CommandSource {
    private final Set<String> permissions = new HashSet<>();

    public void print(final String message) {
        System.out.println(message);
    }
    
    public boolean isPermitted(final String permission) {
        return this.permissions.contains(permission);
    }

    public boolean addPermission(final String permission) {
        return this.permissions.add(permission);
    }
}
```

In this example the above class will represent a command source. Now create a dispatcher.

```java
final CommandDispatcher<CommandSource> dispatcher = CommandDispatcher.builder(TypeToken.get(CommandSource.class))
        .withMessenger(CommandSource::print)
        .withAuthorizer(CommandSource::isPermitted)
        .build();
```

As you can see, `CommandDispatcherBuilder` has a few functions: `withAuthorizer`, `withAsyncExecutor`, `withMessageProvider`, `withMessenger` and `withRegistrationHandler`. So what are these?

## Authorizer
Grapefruit allows you to specify permissions for each command to make them available only to a certain group of users. However, it doesn't know how to check whether a user is allowed to execute a certain command. That's where `CommandAuthorizer` comes in. You can create a class and implement it, or you can use a lamdba expression as shown above.

Implementing `CommandAuthorizer` looks something like this:
```java
public class MyCommandAuthorizer implements CommandAuthorizer<CommandSource> {

    @Override
    public boolean isAuthorized(final @NotNull CommandSource source, final @NotNull String permission) {
        return source.isPermitted(permission);
    }
}
```

And the lambda expression form:
```java
final CommandAuthorizer<CommandSource> authorizer = CommandSource::isPermitted
```

If you don't need permissions and permission checks, you safely skip this step, Grapefruit by default allows users to execute every command (if no permission and/or authorizer is present).

## Async Executor
As you'll se later, Grapefruit let's you decide whether a command should be executed on a separate thread or not. By default `ForkJoinPool#commonPool` is used, but you are free to use your own `java.util.concurrent.Executor` if you prefer that.
```java
final CommandDispatcher<CommandSource> dispatcher = CommandDispatcher.builder(TypeToken.get(CommandSource.class))
                .withAsyncExecutor(myCustomExecutor)
                .build();
```

## Message Provider
Messages have their own wiki page, you can find it by clicking [here](https://github.com/HgeX/grapefruit/wiki/Messages).

## Messenger
Messenger is responsible for displaying messages to your CommandSource. Grapefruit by default uses a `java.lang.System.Logger` instance to achieve this, so if you are fine with that, you can skip this section. However, in case you need a little bit more sophisticated approach, it's possible to create your own `Messenger`. Just as `CommandAuthorizer`, `Messenger` is also a functional interface, so it's up to you whether you use lamda expressions or a custom class implementing it.

```java
public class MyMessenger implements Messenger<CommandSource> {

    @Override
    public void sendMessage(final @NotNull CommandSource source, final @NotNull String message) {
        source.print(message);
    }
}
```

```java
final Messenger messenger = CommandSource::print
```

## Registration Handler
On certain platforms you might need additional registration logic for each command (a great example could be Minecraft plugins, where you need to register all your commands so that the server can execute them). The easiest way is to use a custom registration handler, like so:
```java
public class MyRegistrationHandler implements CommandRegistrationHandler<CommandSource> {
    
    @Override
    public void accept(final @NotNull CommandRegistrationContext<CommandSource> context) {
        final String[] rootAliases = context.route().get(0).split(" ");
        for (final String alias : rootAliases) {
            // register command
        }
    }
}
```

And then pass it to the dispatcher builder:
```java
final CommandDispatcher<CommandSource> dispatcher = CommandDispatcher.builder(TypeToken.get(CommandSource.class))
        .withRegistrationHandler(new MyRegistrationHandler())
        .build();
```