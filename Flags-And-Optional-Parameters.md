## Similarities
Both optional and flag parameters are optional; this is where the similarities end.

## Major differences
All standard parameters (including optionals) are parsed from the command line based on their indexes. The nth parameter of a command will receive the nth parameter from the command line (given that there is such a parameter and the mapping process doesn't fail). Flag values on the other hand are specified alongside their names (or shorthands). This means that the order of the flags doesn't matter.

## Flag properties
All flag parameters have a name and might have a shorthand as well. A shorthand is only one character long and is usually (but not necessarily) the first character of the name, for instance: name is `flag-name`, shorthand is `f`

## 