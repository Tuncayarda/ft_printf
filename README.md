# ft_printf

`ft_printf` is a C static library that implements nine `printf` conversions and writes formatted output to standard output.

This 42 project explores variadic arguments and number formatting. [ft_printf.c](ft_printf.c) scans the format string, stores flags and numeric fields in `t_fdata`, then uses `va_arg` to pass each value to its conversion handler. The handlers write one byte at a time and return counts that `ft_printf` adds together.

## Build and run

Tested on macOS with `make`, `cc` and `ar`. The library uses POSIX `write`. From the repository root, run the default build to include the bonus helpers required by the parser.

```sh
make
```

Save this as `example.c` beside [ft_printf.h](ft_printf.h).

```c
#include "ft_printf.h"

int main(void)
{
    ft_printf("%-8s| %08d | %#x | %u%%\n", "score", 42, 255u, 100u);
    return 0;
}
```

Link the example with the generated archive.

```console
$ cc -Wall -Wextra -Werror example.c libftprintf.a -o example
$ ./example
score   | 00000042 | 0xff | 100%
```

## Conversions

| Format | Argument | Output |
| --- | --- | --- |
| `%c` | `int` | One character |
| `%s` | `char *` | String |
| `%p` | `unsigned long` | Address in lowercase hexadecimal with a `0x` prefix |
| `%d`, `%i` | `int` | Signed decimal |
| `%u` | `unsigned int` | Unsigned decimal |
| `%x`, `%X` | `unsigned int` | Lowercase or uppercase hexadecimal |
| `%%` | None | Literal `%` |

For `%p`, cast the pointer to `unsigned long` on macOS. The handler reads that integer type from the argument list, which makes this conversion platform-dependent.

## Bonus formatting

These forms matched macOS `printf` in both output and return value for the cases tested.

| Form | Conversions | Effect |
| --- | --- | --- |
| Width, as in `%8s` | All nine | Pad on the left with spaces to a minimum width |
| `-`, as in `%-8s` | All nine | Pad on the right with spaces |
| `0`, as in `%08d` | `d i u x X %` | Pad with zeros |
| `+` or space, as in `%+d` or `% d` | `d i` | Prefix nonnegative values with a plus sign or a space |
| `#`, as in `%#x` | `x X` | Prefix nonzero values with `0x` or `0X` |
| Precision, as in `%.4d` | `d i u x X` | Set the minimum digit count |
| Precision, as in `%8.4s` or `%-8.4s` | `s` | Limit the string to four bytes before padding |

## Limits

- Width and precision must be written as digits. The parser does not support `*` or length modifiers.
- Some flag combinations differ from `printf`. For example, `%+.4d` with `42` prints `+42` and returns zero. macOS `printf` prints `+0042` and returns five.
- The byte count assumes every `write` succeeds. Output errors are ignored.
