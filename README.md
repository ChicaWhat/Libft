# Libft

*Este proyecto ha sido creado como parte del currículo de 42 por carmegon.*

*This project has been created as part of the 42 curriculum by carmegon.*

---

## 🇪🇸 Español

---

### Descripción

Libft es el primer proyecto del currículo de 42. El objetivo es programar desde cero una librería estática en C con funciones de uso general: muchas son reimplementaciones de funciones de la libc y otras son utilidades adicionales para trabajar con cadenas y memoria.

Esta librería es la base de los proyectos posteriores: en 42 no se puede usar la libc libremente, así que cada proyecto se apoya en su propia libft.

**Características principales:**
- Funciones de clasificación de caracteres: `ft_isalpha`, `ft_isdigit`, `ft_isalnum`, `ft_isascii`, `ft_isprint`
- Manejo de memoria: `ft_memset`, `ft_bzero`, `ft_memcpy`, `ft_memmove`, `ft_memchr`, `ft_memcmp`, `ft_calloc`
- Manejo de cadenas: `ft_strlen`, `ft_strlcpy`, `ft_strlcat`, `ft_strchr`, `ft_strrchr`, `ft_strncmp`, `ft_strnstr`, `ft_strdup`, `ft_toupper`, `ft_tolower`
- Funciones adicionales: `ft_substr`, `ft_strjoin`, `ft_strtrim`, `ft_split`, `ft_itoa`, `ft_strmapi`, `ft_striteri`
- Conversión de números: `ft_atoi`, `ft_itoa`
- Escritura en file descriptors: `ft_putchar_fd`, `ft_putstr_fd`, `ft_putendl_fd`, `ft_putnbr_fd`
- Código organizado por categorías en carpetas: `str/`, `mem/`, `nbr/`, `file/` y `others/`

---

### Instrucciones

**Requisitos del sistema:**
- Sistema operativo Linux o macOS
- Compilador `cc` (`gcc` o `clang`)
- `make`

**Compilación:**
```bash
git clone <url-del-repositorio>
cd Libft
make
```

Esto genera la librería estática `libft.a`.

**Uso en otro proyecto:**
```c
#include "libft.h"
```
```bash
cc -Wall -Wextra -Werror main.c -L. -lft -o programa
```

**Limpieza:**
```bash
make clean    # elimina objetos
make fclean   # elimina objetos y la librería
make re       # recompila desde cero
```

---

### Ejemplos de uso

```c
#include "libft.h"

int	main(void)
{
	char	**words;
	char	*joined;

	words = ft_split("hola mundo desde 42", ' ');
	joined = ft_strjoin(words[0], words[1]);
	ft_putendl_fd(joined, 1);              // holamundo
	ft_putnbr_fd(ft_atoi("  -42abc"), 1);  // -42
	return (0);
}
```

---

### Recursos

**Documentación oficial:**
- `man 3 string` — funciones de cadenas de la libc
- `man 3 ctype` — funciones de clasificación de caracteres
- `man 3 memmove`, `man 3 strlcpy`, `man 3 calloc` — comportamiento exacto de las funciones originales
- [GNU Make Manual](https://www.gnu.org/software/make/manual/make.html) — referencia de Makefiles

**Uso de Inteligencia Artificial:**
Este README se ha redactado con ayuda de IA (Claude, de Anthropic) a partir del código del proyecto.

---
---

## 🇬🇧 English

---

### Description

Libft is the first project of the 42 curriculum. The goal is to write, from scratch, a static C library of general-purpose functions: many of them are reimplementations of libc functions, and others are extra utilities to work with strings and memory.

This library is the foundation for the following projects: at 42 the libc cannot be used freely, so every project relies on its own libft.

**Main features:**
- Character classification: `ft_isalpha`, `ft_isdigit`, `ft_isalnum`, `ft_isascii`, `ft_isprint`
- Memory handling: `ft_memset`, `ft_bzero`, `ft_memcpy`, `ft_memmove`, `ft_memchr`, `ft_memcmp`, `ft_calloc`
- String handling: `ft_strlen`, `ft_strlcpy`, `ft_strlcat`, `ft_strchr`, `ft_strrchr`, `ft_strncmp`, `ft_strnstr`, `ft_strdup`, `ft_toupper`, `ft_tolower`
- Additional functions: `ft_substr`, `ft_strjoin`, `ft_strtrim`, `ft_split`, `ft_itoa`, `ft_strmapi`, `ft_striteri`
- Number conversion: `ft_atoi`, `ft_itoa`
- Writing to file descriptors: `ft_putchar_fd`, `ft_putstr_fd`, `ft_putendl_fd`, `ft_putnbr_fd`
- Code organised by category in folders: `str/`, `mem/`, `nbr/`, `file/` and `others/`

---

### Instructions

**System requirements:**
- Linux or macOS operating system
- `cc` compiler (`gcc` or `clang`)
- `make`

**Build:**
```bash
git clone <repository-url>
cd Libft
make
```

This creates the static library `libft.a`.

**Using it in another project:**
```c
#include "libft.h"
```
```bash
cc -Wall -Wextra -Werror main.c -L. -lft -o program
```

**Cleanup:**
```bash
make clean    # removes object files
make fclean   # removes objects and the library
make re       # full recompile from scratch
```

---

### Usage examples

```c
#include "libft.h"

int	main(void)
{
	char	**words;
	char	*joined;

	words = ft_split("hello world from 42", ' ');
	joined = ft_strjoin(words[0], words[1]);
	ft_putendl_fd(joined, 1);              // helloworld
	ft_putnbr_fd(ft_atoi("  -42abc"), 1);  // -42
	return (0);
}
```

---

### Resources

**Official documentation:**
- `man 3 string` — libc string functions
- `man 3 ctype` — character classification functions
- `man 3 memmove`, `man 3 strlcpy`, `man 3 calloc` — exact behaviour of the original functions
- [GNU Make Manual](https://www.gnu.org/software/make/manual/make.html) — Makefile reference

**Use of Artificial Intelligence:**
This README was written with the help of AI (Claude by Anthropic), based on the project's code.
