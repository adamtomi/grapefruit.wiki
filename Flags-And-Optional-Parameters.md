## Similarities
Both optional and flag parameters are optional; this is where the similarities end.

## Major differences
All standard parameters (including optionals) are parsed from the command line based on their indexes. The nth parameter of a command will receive the nth parameter from the command line (given that there is such a parameter and the mapping process doesn't fail). Flag values on the other hand are specified alongside their names (or shorthands). This means that flags can be specified in any order.

## Specifying flags
There are two main formats: `--<flag-name>` or `-shorthand`. Say the flag name is "flag" and the shorthand is "f", the two formats look like: `--flag` and `-f`. Shorthands can be grouped together like this: `-abc 10 hello-there 76.14` where `a` is an integer flag, `b` is a string flag and `c` is a double flag.

## Flag types
Most flags have a name and a value, like `--flag 98`. In this case, `--flag` is the flag name and `98` is the value. Flags whose values is of type boolean are called presence flags, and can be simplified. Specifying them means the value should be true, otherwise the value is false.

## Defining flag arguments
It's as easy as it gets, really ;) :
```java
@CommandDefinition(route = "test")
public void testCommand(final @Flag("some-flag") int count) {

}
```

If *count* would be a standard parameter, the command line would like this: `test 10`. However, `@Flag` is present, which turns the parameter into a flag. Now the command line looks more like this: `test --some-flag 10`. Specifying a shorthand isn't necessary, but recommended.
```java
@CommandDefinition(route = "test")
public void testCommand(final @Flag(value = "some-flag", shorthand = 's') int count) {

}
```

Now it's up to the user whether they prefer the name, or use the shorthand instead (which would look like this: `test -s 10`). If there are more then one parameters (not just flags, but any kind of parameters), it is possible to specify flags in any order, as long as all the route itself is first *(meaning that `--some-flag 10 test` is invalid and will result in an error)*.