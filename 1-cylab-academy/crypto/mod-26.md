# Mod 26 — CyLab Academy (Crypto, Easy)

## Challenge

The challenge gives a secret message. The letters are mixed up, but the spaces and the flag's `{ }` are still there.

## Approach

"Mod 26" plus moved letters means this is **ROT13**. ROT13 moves every letter 13 steps forward. You can tell because:

- the spaces and word lengths stay the same
- numbers and symbols do not change
- only letters move (both big and small letters)

## Solution

I put the message into **CyberChef** (gchq.github.io/CyberChef) and used the **ROT13** tool. The output was the flag.

```
Input: <ciphertext>  -> [ROT13] ->  Output: academy{...}
```

![CyberChef turning the text back with ROT13](../../images/mod-26.png)

## Flag

`academy{...}`

## What I learned

- ROT13 only hides text, it does not protect it. There is no key and anyone can turn it back, so it is not safe.
- The useful skill is to guess the cipher type from
