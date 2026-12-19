# Get Next Line

Read a text stream one line at a time in C. The function keeps any bytes after the first newline for the next call, so a single read can supply several lines.

## Using the function

Call `get_next_line(fd)` repeatedly. Each returned string includes the newline if one was present. Free each line after using it. A null pointer signals end of input or an error.

Save this example as `demo.c` in the repository root.

```c
#include "get_next_line.h"
#include <stdio.h>

int main(void)
{
    char *line;

    while ((line = get_next_line(STDIN_FILENO)) != NULL)
    {
        fputs(line, stdout);
        free(line);
    }
    return 0;
}
```

Compile with a C compiler on Linux. The example deliberately uses a small buffer to exercise reads across a line boundary.

```sh
cc -Wall -Wextra -Werror -D BUFFER_SIZE=4 demo.c get_next_line.c get_next_line_utils.c -o demo
printf 'first\nsecond' | ./demo
```

The output preserves both lines, including the absence of a final newline.

## Reading from multiple files

The standard implementation shares one remainder. For interleaved reads, include [get_next_line_bonus.h](get_next_line_bonus.h) and compile with `get_next_line_bonus.c` and `get_next_line_utils_bonus.c` instead. This version stores a separate remainder for each descriptor from 0 through 1023. Both headers default to a buffer size of 22 bytes.

Part of the 42 Network curriculum at 1337 Coding School.
