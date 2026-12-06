# Crumb Trail — TUCTF (Forensics)

## Challenge

We get `logged.zip`, which contains:

- `debug.log` — a debug log from an application
- `flag.enc` — the flag, encrypted with AES

The log asks (in effect) whether leaving this kind of debug output is really
dangerous. The goal is to decrypt `flag.enc`.

## Approach

The log leaks a **known plaintext / ciphertext pair**: encrypting
`TESTTESTTESTTEST` produced `0f04be8032d87f4b4084e12b2c82300c`. AES itself is not
broken, but the log also hints that the key is derived from a small random number
with `key = sha256(str(n))[:16]`.

If `n` has a small range, I can just try values of `n`, build the key the same
way, encrypt the known plaintext, and stop when the output matches the leaked
ciphertext. That recovers the exact key used for `flag.enc`.

## Solution

```python
import hashlib
from cryptography.hazmat.primitives.ciphers import Cipher, algorithms, modes

pt    = b'TESTTESTTESTTEST'
known = bytes.fromhex('0f04be8032d87f4b4084e12b2c82300c')

for n in range(0, 10_000_000):
    k = hashlib.sha256(str(n).encode()).digest()[:16]
    if Cipher(algorithms.AES(k), modes.ECB()).encryptor().update(pt) == known:
        print('n =', n)
        ct = open('flag.enc', 'rb').read()
        print(Cipher(algorithms.AES(k), modes.ECB()).decryptor().update(ct))
        break
```

The match came at **`n = 482143`** in under four seconds. The same key decrypts
`flag.enc` with AES-ECB (PKCS7 padding `\x02\x02` at the end).

## Flag

`TUCTF{H0p3_y0u_l1ke_d3bug_P13}`

## What I learned

So yes — the debug log really is that dangerous. A known plaintext/ciphertext
pair plus a key derived from a **low-entropy seed** turns "strong" AES into a
few seconds of brute force. Secrets and key material should never end up in logs,
and keys must come from a cryptographically secure source, not a small integer.
