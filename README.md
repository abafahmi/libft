readme_content = """# Libft - Personal C Library

## 📝 Description
Libft is a foundational project at 42 School. The goal is to recreate various standard C library functions, as well as additional utility functions that will be used in future projects. This library serves as a robust toolbox for C programming, emphasizing memory management and low-level logic.

## 🛠️ Features

### I. Libc Functions
Re-implementations of standard functions from `<ctype.h>`, `<string.h>`, and `<stdlib.h>`:

| Character Checks | String Manipulation | Memory Management | Conversion |
| :--- | :--- | :--- | :--- |
| `ft_isalpha` | `ft_strlen` | `ft_memset` | `ft_atoi` |
| `ft_isdigit` | `ft_strlcpy` | `ft_bzero` | `ft_toupper` |
| `ft_isalnum` | `ft_strlcat` | `ft_memcpy` | `ft_tolower` |
| `ft_isascii` | `ft_strchr` | `ft_memmove` | |
| `ft_isprint` | `ft_strrchr` | `ft_memchr` | |
| | `ft_strncmp` | `ft_memcmp` | |
| | `ft_strnstr` | `ft_calloc` | |
| | `ft_strdup` | | |

### II. Additional Functions
Non-standard functions for string and memory handling:

| Function | Description |
| :--- | :--- |
| `ft_substr` | Returns a substring from a string. |
| `ft_strjoin` | Concatenates two strings into a new one. |
| `ft_strtrim` | Trims specific characters from the start and end of a string. |
| `ft_split` | Splits a string into an array using a delimiter. |
| `ft_itoa` | Converts an integer to a string. |
| `ft_strmapi` | Applies a function to each character of a string (new string). |
| `ft_striteri` | Applies a function to each character of a string (in-place). |
| `ft_putchar_fd` | Outputs a character to a file descriptor. |
| `ft_putstr_fd` | Outputs a string to a file descriptor. |
| `ft_putendl_fd` | Outputs a string followed by a newline to a file descriptor. |
| `ft_putnbr_fd` | Outputs an integer to a file descriptor. |

### III. Bonus Functions (Linked Lists)
Functions to manipulate a custom `t_list` structure:

- `ft_lstnew`: Create a new list element.
- `ft_lstadd_front`: Add an element to the beginning of the list.
- `ft_lstsize`: Count the number of elements in the list.
- `ft_lstlast`: Get the last element of the list.
- `ft_lstadd_back`: Add an element to the end of the list.
- `ft_lstdelone`: Delete a single element.
- `ft_lstclear`: Delete and free an entire list.
- `ft_lstiter`: Iterate over a list and apply a function.
- `ft_lstmap`: Create a new list by applying a function to each element.

## 🚀 Usage

### Compilation
To compile the library, run: make

To compile with bonus functions: make bonus

## Cleanup

make clean: Removes object files.

make fclean: Removes object files and the libft.a library.

make re: Recompiles the entire library.