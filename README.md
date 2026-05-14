*This project has been created as part of the 42 curriculum by zdudas.*

# Libft — Your very first own library

## Description

Libft is a C library that reimplements a set of standard libc functions alongside additional utility functions useful for future 42 projects. The goal is to deeply understand how these foundational functions work by building them from scratch, without relying on the original implementations. The result is a static library (`libft.a`) that can be linked into any future C project.

The library is split into two parts:

- **Part 1** — Reimplementations of standard libc functions (string manipulation, memory operations, character checks, type conversions)
- **Part 2** — Additional utility functions not present in libc (string operations, output functions, etc.)

---

## Instructions

### Compilation

```bash
cd libft
make
```

This produces `libft.a` in the `libft/` directory.

### Available Makefile rules

| Rule     | Effect                                      |
|----------|---------------------------------------------|
| `make`   | Compile the library (`libft.a`)             |
| `make clean`  | Remove object files                    |
| `make fclean` | Remove object files and `libft.a`      |
| `make re`     | `fclean` + recompile                   |

### Usage

Copy the `libft/` folder (sources + `Makefile` + `libft.h`) into your project, compile it, then link against it:

```bash
gcc -Wall -Wextra -Werror main.c -L./libft -lft -o my_program
```

Include the header in your source files:

```c
#include "libft.h"
```

---

## Function Reference

### Part 1 — Libc functions

| Function | Description |
|---|---|
| `ft_isalpha` | Returns 1 if `c` is an alphabetic character, 0 otherwise |
| `ft_isdigit` | Returns 1 if `c` is a decimal digit, 0 otherwise |
| `ft_isalnum` | Returns 1 if `c` is alphanumeric, 0 otherwise |
| `ft_isascii` | Returns 1 if `c` fits in the ASCII set, 0 otherwise |
| `ft_isprint` | Returns 1 if `c` is a printable character, 0 otherwise |
| `ft_strlen` | Returns the length of the string `s` |
| `ft_memset` | Fills `len` bytes of `b` with byte value `c` |
| `ft_bzero` | Writes `n` zero bytes to `s` |
| `ft_memcpy` | Copies `n` bytes from `src` to `dst` |
| `ft_memmove` | Copies `n` bytes from `src` to `dst`, handles overlap |
| `ft_strlcpy` | Copies up to `dstsize - 1` chars from `src` to `dst`, NUL-terminates |
| `ft_strlcat` | Appends `src` to `dst`, NUL-terminates, returns total length |
| `ft_toupper` | Converts `c` to uppercase |
| `ft_tolower` | Converts `c` to lowercase |
| `ft_strchr` | Returns pointer to first occurrence of `c` in `s` |
| `ft_strrchr` | Returns pointer to last occurrence of `c` in `s` |
| `ft_strncmp` | Compares up to `n` characters of `s1` and `s2` |
| `ft_memchr` | Scans `n` bytes of `s` for first occurrence of `c` |
| `ft_memcmp` | Compares `n` bytes of `s1` and `s2` |
| `ft_strnstr` | Finds `needle` in `haystack` within `len` characters |
| `ft_atoi` | Converts string `str` to integer |
| `ft_calloc` | Allocates `count * size` zero-initialised bytes |
| `ft_strdup` | Returns a malloc'd copy of string `s1` |

### Part 2 — Additional functions

| Function | Description |
|---|---|
| `ft_substr` | Returns a malloc'd substring of `s` starting at `start`, length `len` |
| `ft_strjoin` | Returns a malloc'd concatenation of `s1` and `s2` |
| `ft_strtrim` | Returns a malloc'd copy of `s1` with leading/trailing chars from `set` removed |
| `ft_split` | Splits `s` by delimiter `c`, returns a NULL-terminated array of strings |
| `ft_itoa` | Returns a malloc'd string representation of integer `n` |
| `ft_strmapi` | Applies function `f` to each character of `s`, returns new malloc'd string |
| `ft_striteri` | Applies function `f` to each character of `s` in place |
| `ft_putchar_fd` | Writes character `c` to file descriptor `fd` |
| `ft_putstr_fd` | Writes string `s` to file descriptor `fd` |
| `ft_putendl_fd` | Writes string `s` followed by newline to file descriptor `fd` |
| `ft_putnbr_fd` | Writes integer `n` to file descriptor `fd` |

---

## Resources

- [C standard library reference — cppreference.com](https://en.cppreference.com/w/c)
- [man7.org — Linux man pages](https://man7.org/linux/man-pages/)
- [42 Norm](https://github.com/42School/norminette)
- [norminette tool](https://github.com/42School/norminette)

### AI usage

Claude Code (claude.ai/code) was used to generate the `README.md` file based on the subject requirements and the existing source files. All library code was written independently.
