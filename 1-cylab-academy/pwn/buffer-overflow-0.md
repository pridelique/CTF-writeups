# buffer overflow 0 — picoGym (Binary Exploitation, Easy)

## Challenge
A C program that reads my input and copies it into a small buffer. I am given the
binary `vuln` and its source `vuln.c`. The goal is to make the program misbehave
so it prints the flag.

## Approach
I read the source code first, and the code itself told me exactly what to do.

**Clue 1 — how the flag comes out.** I saw a function that prints the flag:

```c
void sigsegv_handler(int sig) {
  printf("%s\n", flag);
  exit(1);
}
```

A few lines down, `main` connects it to the crash signal:

```c
signal(SIGSEGV, sigsegv_handler);
```

So the moment I read these two lines, I knew: **if I make the program crash
(a segmentation fault), it will print the flag by itself.** I do not need to
control the return address — I only need to break the program.

**Clue 2 — how to crash it.** Then I looked for an unsafe buffer:

```c
void vuln(char *input){
  char buf2[16];
  strcpy(buf2, input);
}
```

`buf2` is only 16 bytes, and `strcpy` copies the input **without checking its
length** (the same kind of unsafe function as `gets` from my notes). So this line
told me: **if I send more than 16 bytes, it overflows `buf2` and crashes.**

**Clue 3 — how my input gets there.** In `main`, my input is read with
`gets(buf1)` and passed into `vuln(buf1)`, so whatever I type reaches the unsafe
`strcpy`.

Putting the three clues together: send a long input -> `strcpy` overflows ->
segfault -> `sigsegv_handler` prints the flag.

## Solution
I launched the instance and sent a long string (50 "A" characters) to the
program:

```
python3 -c "print('A'*50)" | nc saturn.picoctf.net <port>
```

The input was much longer than the 16-byte buffer, so the program crashed, the
`sigsegv_handler` ran, and it printed the flag.

![Sending the long input and getting the flag](../../images/buffer-overflow-0.png)

## Flag
`academy{...}`

## What I learned
This is my first real buffer overflow. The key ideas:

- **`strcpy` (like `gets`) is unsafe** because it does not check the length of the
  input against the size of the buffer. Writing past the end of a buffer is a
  buffer overflow, and it corrupts nearby memory.
- Here the overflow only needed to **crash** the program, because the crash
  handler printed the flag. In harder challenges the goal is to control exactly
  what the overflow overwrites (like the return address) to redirect the program.
- The fix is to use length-safe functions (`fgets`, `strncpy`) and always check
  input size against the buffer. This is the low-level version of the same lesson
  from web security: never trust the size or content of user input.
