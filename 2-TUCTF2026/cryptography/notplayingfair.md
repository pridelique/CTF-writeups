# notplayingfair — TUCTF (Cryptography)

## Challenge

The prompt is written like a Shakespeare quote:

> totally hecked everything, when ordeals reward determination, invest
> succulently, happy all rewarded vetted entaglement sensually taken. Sorry was
> just trying to get on my shakespear if you feel me. Been thinking a lot about
> columns and boxes recently. Just me I guess. Here is a string
> `xpxhhrjzkzlebvvydasqvkkoahcr` good luck!

The goal is to recover the flag `TUCTF{...}` from that string.

## Approach

Two things stand out:

1. **The acrostic.** Taking the first letter of each word in the first sentence
   spells a hidden message:
   **t**otally **h**ecked **e**verything **w**hen **o**rdeals **r**eward
   **d**etermination **i**nvest **s**ucculently **h**appy **a**ll **r**ewarded
   **v**etted **e**ntaglement **s**ensually **t**aken → **"the word is harvest"**.
   So the key is `harvest`.

2. **"columns and boxes".** This points at the **Playfair cipher**, which builds a
   5×5 box from a keyword and encrypts two letters at a time using their rows and
   columns (challenge name: *notplayingfair* → Play**fair**).

So: Playfair, key `harvest`, decrypt the ciphertext.

## Solution

```python
key = 'harvest'
ct  = 'xpxhhrjzkzlebvvydasqvkkoahcr'

# build the 5x5 square (i/j merged)
s = ''
for c in key + 'abcdefghiklmnopqrstuvwxyz':
    c = 'i' if c == 'j' else c
    if c not in s:
        s += c
pos = {c: (i // 5, i % 5) for i, c in enumerate(s)}

out = ''
for a, b in zip(ct[::2], ct[1::2]):
    (r1, c1), (r2, c2) = pos[a], pos[b]
    if r1 == r2:                       # same row -> shift left
        out += s[r1*5 + (c1-1) % 5] + s[r2*5 + (c2-1) % 5]
    elif c1 == c2:                     # same column -> shift up
        out += s[((r1-1) % 5)*5 + c1] + s[((r2-1) % 5)*5 + c2]
    else:                              # rectangle -> swap columns
        out += s[r1*5 + c2] + s[r2*5 + c1]
print(out)
```

This decrypts to `yourealxlydzcryptedmyciphebv`. Reading it back it says
**"you really decrypted my cipher"**: the `x` between `ll` is normal Playfair
padding (it separates a doubled letter), and the odd tail comes from padding at
the end of the message.

## Flag

`TUCTF{youreallydecryptedmycipher}`

## What I learned

Always read the *flavour text* in a crypto challenge — the acrostic hid the key in
plain sight, and "columns and boxes" named the cipher. Playfair works on letter
pairs in a 5×5 grid (with i/j merged) and inserts filler letters like `x` between
repeated characters, so a stray `x` in the output is usually padding, not part of
the message.
