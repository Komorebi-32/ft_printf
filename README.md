*This project has been created as part of the 42 curriculum by bkaras-g.*

# ft_printf

## Description

A simplified version of the C function `printf`. The goal is to learn how a function can accept any number of arguments.

| Conversion | Prints |
|---|---|
| `%c` | A character |
| `%s` | A string |
| `%p` | A pointer, in hexadecimal |
| `%d`, `%i` | A signed integer |
| `%u` | An unsigned integer |
| `%x`, `%X` | An integer in hexadecimal, in lower or upper case |
| `%%` | A percent sign |

Like the original, `ft_printf` returns the number of characters it printed. It does not handle flags, width or precision, and it has no internal buffer.

## Instructions

You need a C compiler and `make`.

```bash
git clone https://github.com/Komorebi-32/ft_printf.git
cd ft_printf
make
```

This builds `libftprintf.a`, which includes the functions it needs from my [libft](https://github.com/Komorebi-32/libft).

```c
#include "ft_printf.h"

int	main(void)
{
	ft_printf("%s is %d, or %x in hexadecimal\n", "The answer", 42, 42);
	return (0);
}
```

```console
$ cc main.c -I. -Ilibft libftprintf.a -o demo && ./demo
The answer is 42, or 2a in hexadecimal
```

The files `tests_*.c` compare the results with the original `printf`.

## Resources

- [`printf` manual page](https://man7.org/linux/man-pages/man3/printf.3.html)
- [`stdarg` manual page](https://man7.org/linux/man-pages/man3/stdarg.3.html), about functions with a variable number of arguments
- [Subject](ft_printf.en.subject.pdf) (PDF)

### How AI was used

- AI was used as a teaching assistant. Apart from some rare boilerplate, the code was not generated with AI.
- This README was drafted with Claude (Anthropic) from the source code and the subject.

## License

My code is under the [GPL-3.0](LICENSE) license.
