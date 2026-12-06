# Faulty Archive — TUCTF (Forensics)

## Challenge

We get an archive with four files:

- `archive.b64` — a JWT (JSON Web Token)
- `portal.log` — an application log
- `public.pem` — an RSA public key
- `flag.enc` — the flag, RSA-encrypted

The goal is to decrypt `flag.enc`.

## Approach

`flag.enc` is encrypted with the RSA key in `public.pem`, so I need the matching
private key. With a single 2048-bit modulus that is not feasible — unless the
challenge leaks a weakness. The name "Faulty Archive" and the extra `portal.log`
hinted at an old/backup key lying around, so I looked for a second key first.

- `archive.b64` decodes to a JWT whose payload references `key-archive-03` and
  points at `portal.log` as the `archive_location`.
- In `portal.log`, a `payload=` line base64-decodes to a **second RSA public key**
  (`n2`, `e = 65537`) — an old key that was never removed.

Two RSA moduli from the same system is the classic setup for a **shared-prime
(common-factor) attack**: if `n1` and `n2` reuse a prime `p`, then
`gcd(n1, n2) = p`, which breaks both keys instantly.

## Solution

```bash
python3 -c "
from math import gcd
import base64, re
n1 = int(open('public.pem').read().split('n=')[1].split()[0])
p2 = base64.b64decode(re.search(r'payload=(\S+)', open('portal.log').read()).group(1)).decode()
n2 = int(p2.split('n=')[1].split()[0]); e = 65537
c  = int(open('flag.enc').read().strip())
p = gcd(n1, n2)                     # shared prime
q = n1 // p
d = pow(e, -1, (p-1)*(q-1))         # private exponent
m = pow(c, d, n1)
print(m.to_bytes((m.bit_length()+7)//8, 'big'))
"
```

`gcd(n1, n2)` came back greater than 1, which confirmed the shared prime.
Dividing `n1` by `p` gives `q`, then the private exponent `d` decrypts `flag.enc`.

## Flag

`TUCTF{W@tch_Out_f0r_Th3_Backup}`

## What I learned

When an RSA challenge hands you **more than one modulus**, always `gcd` them
before anything else. Reusing a prime across keys (often from a leftover backup
key, as the flag hints) collapses RSA security completely — recovering one factor
breaks every key that shares it.
