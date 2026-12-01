# Obedient Cat — CyLab Academy (General, Easy)

## Challenge

A file is provided for download; the flag is inside it.

## Approach

The name hints at `cat`

## Solution 1

Downloaded the file and opened it in Notepad -> the flag was there in plain text.

## Solution 2 (terminal)

```bash
wget <url>
cat flag
```

- `wget <url>` fetches the file over HTTP and saves it to the current directory
  (named `flag`, from the end of the URL).
- `cat flag` prints the file's contents to the terminal — the flag.

I opened it in Notepad first, then redid it in the terminal to get used to the commands.

## Flag

`academy{...}`

## What I learned

Always start by actually reading what you're given. The simplest challenges just
test whether you open the file.
