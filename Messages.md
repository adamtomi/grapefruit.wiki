## Quick Note
If you're ok with the default messages and don't plan on adding custom parameter resolvers (which is unlikely to be honest), you can skip to the next page.

## Builtin Messages
Grapefruit currently has the following messages:
| Constant | Key | Variable(s) |
|:----------|:-----|:-------------|
| `AUTHORIZATION_ERROR` | `dispatcher.authorization-error` | `{permission}` |
| `FAILED_TO_EXECUTE_COMMAND` | `dispatcher.failed-to-execute-command` | `{commandline}` |
| `NO_SUCH_COMMAND` | `dispatcher.no-such-command` | `{name}` |
| `TOO_FEW_ARGUMENTS` | `dispatcher.too-few-arguments` | `{syntax}` |
| `TOO_MANY_ARGUMENTS` | `dispatcher.too-many-arguments` | `{syntax}` |
| `UNRECOGNIZED_COMMAND_FLAG` | `dispatcher.unrecognized-command-flag` | `{input}` |
| `ILLEGAL_COMMAND_SOURCE` | `dispatcher.illegal-command-source` | `{found}`, `{required}` |
| `INVALID_BOOLEAN_VALUE` | `parameter.invalid-boolean-value` | `{input}`, `{options}` |
| `INVALID_NUMBER_VALUE` | `parameter.invalid-number-value` | `{input}` |
| `NUMBER_OUT_OF_RANGE` | `parameter.number-out-of-range` | `{min}`, `{max}` |
| `QUOTED_STRING_INVALID_TRAILING_CHARATER` | `parameter.quoted-string-invalid-trailing-character` | `{input}` |
| `STRING_REGEX_ERROR` | `parameter.string-regex-error` | `{input}`, `{regex}` |
| `MISSING_FLAG_VALUE` | `parameter.missing-flag-value` | `{input}` |

