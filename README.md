# get_next_line — Read One Line at a Time

> **42KL Core — Module 1**

A C function that reads a single line from a file descriptor each time it is called. Handles any valid file descriptor (files, stdin, pipes), supports multiple simultaneous file descriptors via the bonus variant, and uses a configurable internal buffer size.

---

## 📁 Project Structure

```
m1/get_next_line/
├── get_next_line.h              # Prototypes + BUFFER_SIZE macro
├── get_next_line.c              # Mandatory: single fd implementation
├── get_next_line_utils.c        # Helper string functions
├── get_next_line_bonus.h        # Bonus prototypes
├── get_next_line_bonus.c        # Bonus: multiple fd implementation
└── get_next_line_utils_bonus.c  # Bonus helper functions
```

---

## 🔍 How It Works

`get_next_line` maintains a **static buffer** per file descriptor. On each call it:

1. Checks whether the static buffer already contains a complete line (up to and including `\n`).
2. If not, reads chunks of `BUFFER_SIZE` bytes from the file descriptor and appends them to the buffer.
3. Once a newline is found (or EOF is reached), it extracts and returns the current line, leaving any remainder in the static buffer for the next call.
4. Returns `NULL` when no more data is available (EOF or error).

```
   fd ──► [read BUFFER_SIZE bytes] ──► static buffer
                                            │
                              ┌─────────────┘
                              ▼
                    found '\n' or EOF?
                         │
                    Yes ──┼──► return line (heap-allocated)
                         │
                    No   └──► read more
```

---

## 📋 Function Signature

```c
char *get_next_line(int fd);
```

| Parameter | Description |
|---|---|
| `fd` | Any valid open file descriptor |

**Return value:**
- A heap-allocated string containing the next line, **including the terminating `\n`** (if present).
- `NULL` on EOF or error.

---

## 🔧 Buffer Size

The read buffer size is controlled by the `BUFFER_SIZE` macro, which defaults to `42`:

```c
#ifndef BUFFER_SIZE
# define BUFFER_SIZE 42
#endif
```

Override at compile time:

```bash
gcc -D BUFFER_SIZE=4096 ...
```

---

## 🚀 Usage

### Single file descriptor

```c
#include "get_next_line.h"
#include <fcntl.h>
#include <stdio.h>
#include <stdlib.h>

int main(void) {
    int   fd = open("file.txt", O_RDONLY);
    char *line;

    while ((line = get_next_line(fd)) != NULL) {
        printf("%s", line);
        free(line);
    }
    close(fd);
    return 0;
}
```

### Reading from stdin

```c
char *line;
while ((line = get_next_line(0)) != NULL) {
    printf(">> %s", line);
    free(line);
}
```

---

## 🎯 Bonus — Multiple File Descriptors

The bonus version uses a **static array** indexed by `fd` instead of a single static pointer, allowing you to interleave reads across multiple descriptors without losing state:

```c
#include "get_next_line_bonus.h"

int fd1 = open("a.txt", O_RDONLY);
int fd2 = open("b.txt", O_RDONLY);

char *line1 = get_next_line(fd1);  // first line of a.txt
char *line2 = get_next_line(fd2);  // first line of b.txt
char *line3 = get_next_line(fd1);  // second line of a.txt
```

---

## 🛠️ Build

Compile directly with your project:

```bash
# Mandatory version
gcc -Wall -Wextra -Werror -D BUFFER_SIZE=42 \
    get_next_line.c get_next_line_utils.c main.c -o gnl

# Bonus version
gcc -Wall -Wextra -Werror -D BUFFER_SIZE=42 \
    get_next_line_bonus.c get_next_line_utils_bonus.c main.c -o gnl_bonus
```

---

## ⚠️ Edge Cases

| Scenario | Behaviour |
|---|---|
| Empty file | Returns `NULL` immediately |
| File ends without `\n` | Returns last line without `\n`, then `NULL` |
| `BUFFER_SIZE <= 0` | Returns `NULL` immediately (invalid configuration) |
| `fd < 0` | Returns `NULL` immediately |
| Read error | Returns `NULL` and cleans internal buffer |
| Large files | Works correctly — buffer accumulates across multiple reads |

---

## 📝 Notes

- The caller is responsible for `free()`-ing every returned line.
- Do **not** mix mandatory and bonus files in the same compilation unit.
- The static buffer persists across calls for each `fd`; closing a file descriptor does not automatically reset the buffer.
