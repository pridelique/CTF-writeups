# buffer overflow 1 — picoGym (Binary Exploitation, Medium)

## Challenge
A 32-bit C program that reads my input into a small buffer. I get the binary
`vuln` and its source `vuln.c`. This time there is no crash handler: I have to
make the program jump to a `win()` function myself.

## Approach
I read the source first.

**Clue 1 — the target.** There is a `win()` function that opens `flag.txt` and
prints it:

```c
void win() {
  char buf[FLAGSIZE];
  ...
  fgets(buf,FLAGSIZE,f);
  printf(buf);
}
```

But nothing ever calls `win()`. So my goal is to **redirect the program to run
`win()` by myself.**

**Clue 2 — the overflow.** The vulnerable function reads input with `gets`, which
has no length check:

```c
void vuln(){
  char buf[BUFSIZE];   // 32 bytes
  gets(buf);
  ...
}
```

So I can overflow `buf` and keep writing until I reach the saved **return
address** on the stack. From my notes: when `vuln` runs `ret`, it pops the return
address into the instruction pointer. If I overwrite that address with the
address of `win()`, the program jumps to `win()` instead of returning normally.

**Clue 3 — the two values I need.** To build the payload I need the address of
`win` and the exact distance (offset) from `buf` to the return address. I found
both from the binary itself:

```
file vuln     -> ELF 32-bit (so addresses are 4 bytes, little-endian)
objdump -d vuln | grep win   -> 080491e6 <win>
```

Inside `vuln`, the disassembly shows the buffer position:

```
lea -0x28(%ebp),%eax   ; buf is at ebp-0x28  (0x28 = 40 bytes)
```

So the stack from the start of `buf` is:

```
[ buf : 40 bytes ] [ saved EBP : 4 bytes ] [ return address : 4 bytes ]
```

That means the offset to the return address is **40 + 4 = 44 bytes**.

## Solution
My payload is 44 filler bytes, then the address of `win` written in little-endian:

```
payload = b'A'*44 + p32(0x080491e6)
```

I sent it to the server. Without pwntools I did it with Python and `nc`:

```bash
python3 -c "import sys; sys.stdout.buffer.write(b'A'*44 + b'\xe6\x91\x04\x08')" > payload
cat payload - | nc <host> <port>
```

The program printed `Jumping to 0x80491e6` (the address of `win`), ran `win()`,
and printed the flag.

![Sending the payload and getting the flag](../../images/buffer-overflow-1.png)

## Flag
`academy{...}`

## What I learned
This is a real **control flow hijack**, one step past buffer overflow 0:

- Overflowing a buffer lets me overwrite the **saved return address** on the
  stack. When the function returns, execution jumps wherever I put, so I can run
  code that was never meant to run (`win()`).
- To do this I need two things from the binary: the **address** of the target
  function (`objdump`) and the exact **offset** from the buffer to the return
  address (reading the stack layout, here `buf` at `ebp-0x28`).
- Addresses must be written in **little-endian** (`0x080491e6` becomes the bytes
  `\xe6\x91\x04\x08`).
- Real systems defend against this with stack canaries, ASLR, and non-executable
  stacks, and by never using `gets`. This challenge had those protections off so
  the core idea is clear: never trust input length, and never let user data reach
  the return address.
