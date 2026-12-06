# format string 0 — picoGym (Binary Exploitation, Easy)

## Challenge

A C "burger shop" program. I get the binary `format-string-0` and its source. The
goal is to make the program print the flag.

## Approach

I read the source first, and the code showed me what to do.

**Clue 1 — how the flag comes out.** Like the previous challenge, a handler prints
the flag when the program crashes:

```c
void sigsegv_handler(int sig) {
    printf("\n%s\n", flag);
    exit(1);
}
```

It is connected to the crash signal with `signal(SIGSEGV, sigsegv_handler)`. So my
real goal is: **crash the program (segfault) and the flag prints itself.**

**Clue 2 — the format string bug.** The program prints my own input directly:

```c
int count = printf(choice1);   // phase 1
printf(choice2);               // phase 2
```

This is a **format string vulnerability**. The safe way is `printf("%s", choice)`.
Here my input is the format string, so if I type format specifiers like `%d` or
`%s`, `printf` will act on them instead of printing them as text.

**Clue 3 — two phases I must pass.**

- **Phase 1 (serve_patrick):** I must pick a burger that is on the menu, and the
  printed length must be `count > 2 * BUFSIZE` (more than 64) to unlock phase 2.
  Looking at the menu, one item hides a specifier: `Gr%114d_Cheese`. The `%114d`
  tells `printf` to print a number padded to width 114, so the output is long
  enough to pass.
- **Phase 2 (serve_bob):** it prints my choice directly again. One menu item,
  `Cla%sic_Che%s%steak`, contains several `%s`. From my notes, `%s` makes `printf`
  read a pointer from the stack and follow it. Those stack values are not real
  string pointers, so following them hits an invalid address and the program
  crashes.

So: phase 1 send `Gr%114d_Cheese` to reach phase 2, then phase 2 send
`Cla%sic_Che%s%steak` to crash and print the flag.

## Solution

I connected with `nc`, then:

1. Phase 1 input: `Gr%114d_Cheese` -> the output was long enough (count > 64), so
   it moved on to serve Bob.
2. Phase 2 input: `Cla%sic_Che%s%steak` -> the `%s` specifiers made `printf` follow
   bad pointers, the program segfaulted, and the handler printed the flag.

![Entering both burgers and getting the flag](../../images/format-string-0.png)

## Flag

`academy{...}`

## What I learned

This was my first **format string vulnerability**, which is different from a buffer
overflow:

- The bug is passing user input straight into `printf(input)`. The fix is always
  `printf("%s", input)`, so the user's text can never be read as format
  specifiers.
- `%d`, `%x`, and `%s` make `printf` read extra values from the stack even when no
  arguments were given. `%s` is especially dangerous because it dereferences those
  values as pointers, which can leak memory or crash the program.
- The neat trick here was that the format specifiers were hidden inside the menu
  strings themselves, so a "valid" choice was already a payload. It is the same
  core lesson as web security: never let user input be treated as code or
  instructions.
