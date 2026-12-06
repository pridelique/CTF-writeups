# Never Ending Crypto: Forever — TUCTF (Cryptography)

## Challenge

A network service: `nc chal.tuctf.com 30002`. It has 8 levels. Each level shows a
short demo (your text → its encryption) and then fires a stream of **timed**
`Decrypt <...>` challenges you must answer correctly and fast. Answers that arrive
late get `Too slow!` and the level resets. You have to beat all 8 levels in one
connection to get the flag.

## Approach

Every level is **Morse code** with another cipher layered on top, and the layers
build on each other level by level. Because the challenges are timed, you cannot
do them by hand — you need a socket client that reads each `Decrypt` line, undoes
the layers, and replies instantly.

I probed each level by feeding it the alphabet `ABCDEFGHIJKLMNOPQRSTUVWXYZ` and
reading the mapping back:

| Lvl | Name              | Cipher (outermost last)                                              |
| --- | ----------------- | ------------------------------------------------------------------- |
| 0   | Starting Zone     | Morse                                                               |
| 1   | Early Game        | Morse + ROT13                                                       |
| 2   | Turned Around     | Morse + 3-column columnar transposition                            |
| 3   | Picking a Profession | Morse + keyword substitution (keyword `TAILOR`)                 |
| 4   | First Dungeon     | Morse + ROT13 + 3-column transposition                             |
| 5   | New Horizons      | Morse + Vigenère (key `SKYBOAT`)                                   |
| 6   | Coming Together   | Morse + keyword substitution (`WORLD`) + 3-column transposition   |
| 7   | Build Online      | 3-column transposition + period-8 polyalphabetic cipher over a **custom, shuffled Morse alphabet** |

Two traps worth noting: levels 2, 4, 6 and 7 *look* like substitution ciphers in
the demo, but they actually hide a transposition (that is why the demo output of
A–Z is a scrambled alphabet). Level 7 is the hardest: its Morse table is not the
standard one, so I recovered the table and the period-8 key automatically by
probing all 26 letters (feeding `AAAA...`, `BBBB...`, etc.) before playing.

## Solution

One script connects, auto-learns level 7's table/key, then plays all 8 levels and
prints the flag.

```python
import socket, codecs, sys, time

ALPHA = 'ABCDEFGHIJKLMNOPQRSTUVWXYZ'
MORSE = {
 '.-':'A','-...':'B','-.-.':'C','-..':'D','.':'E','..-.':'F','--.':'G',
 '....':'H','..':'I','.---':'J','-.-':'K','.-..':'L','--':'M','-.':'N',
 '---':'O','.--.':'P','--.-':'Q','.-.':'R','...':'S','-':'T','..-':'U',
 '...-':'V','.--':'W','-..-':'X','-.--':'Y','--..':'Z'}

def mdec(m):
    return ''.join(MORSE.get(c, '') for c in m.split())

def untranspose(seq, k=3):              # invert a k-column columnar transposition
    L = len(seq); rows = (L + k - 1) // k
    order = [r*k+c for c in range(k) for r in range(rows) if r*k+c < L]
    out = [None]*L
    for i, ch in enumerate(seq):
        out[order[i]] = ch
    return out

def tstr(s, k=3):
    return ''.join(untranspose(list(s), k))

def kdec(c, key):                        # keyword substitution
    seq = []
    for ch in key + ALPHA:
        if ch not in seq: seq.append(ch)
    rev = {seq[i]: ALPHA[i] for i in range(26)}
    return ''.join(rev.get(ch, ch) for ch in c)

def vdec(c, key):                        # Vigenere decrypt
    ks = [ord(k)-65 for k in key]
    return ''.join(chr((ord(c[i])-65-ks[i % len(ks)]) % 26 + 65) for i in range(len(c)))

class Conn:
    def __init__(self):
        self.s = socket.create_connection(('chal.tuctf.com', 30002)); self.s.settimeout(40); self.buf = b''
    def until(self, m):
        while m not in self.buf:
            d = self.s.recv(4096)
            if not d: raise EOFError
            self.buf += d
        i = self.buf.index(m)+len(m); r = self.buf[:i]; self.buf = self.buf[i:]; return r
    def line(self):
        while b'\n' not in self.buf:
            d = self.s.recv(4096)
            if not d: raise EOFError
            self.buf += d
        i = self.buf.index(b'\n')+1; r = self.buf[:i]; self.buf = self.buf[i:]; return r

# ---- recon: learn level 7's custom Morse table + period-8 key ----
c = Conn()
sym2val = {}; ksA = None
for p in range(26):
    c.until(b'What level?'); c.s.sendall(b'7\n')
    c.until(b'Give me text:'); c.s.sendall((chr(65+p)*26).encode()+b'\n')
    c.until(b'encrypted is ')
    toks = c.line().decode().split()
    sym2val[toks[0]] = p
    if p == 0: ksA = toks
    c.until(b'Decrypt '); c.line()
    time.sleep(3.0); c.s.sendall(b'\n')     # answer late -> "Too slow" -> back to menu
    c.until(b'What level?')
KEY7 = [sym2val[t] for t in untranspose(ksA, 3)[:8]]
c.s.close(); time.sleep(2)

def dec7(line):
    seq = untranspose(line.split(), 3)
    return ''.join(chr((sym2val[t]-KEY7[i % 8]) % 26 + 65) for i, t in enumerate(seq))

DECODERS = {
    0: lambda x: mdec(x),
    1: lambda x: codecs.encode(mdec(x), 'rot_13'),
    2: lambda x: tstr(mdec(x), 3),
    3: lambda x: kdec(mdec(x), 'TAILOR'),
    4: lambda x: codecs.encode(tstr(mdec(x), 3), 'rot_13'),
    5: lambda x: vdec(mdec(x), 'SKYBOAT'),
    6: lambda x: kdec(tstr(mdec(x), 3), 'WORLD'),
    7: lambda x: dec7(x),
}

# ---- play all 8 levels on a fresh connection ----
s = socket.create_connection(('chal.tuctf.com', 30002)); s.settimeout(40)
buf = b''; target = 0
while True:
    try: chunk = s.recv(4096)
    except socket.timeout: break
    if not chunk: break
    sys.stdout.write(chunk.decode(errors='replace')); sys.stdout.flush()
    buf += chunk
    if b'TUCTF{' in buf: break
    moved = True
    while moved:
        moved = False
        marks = sorted([(buf.find(m), t) for m, t in
                        [(b'You beat Level','beat'), (b'What level?','q'),
                         (b'Give me text:','g'), (b'Decrypt ','d')] if buf.find(m) != -1])
        if not marks: break
        i, t = marks[0]
        if t == 'beat':   target += 1; buf = buf[i+14:]; moved = True
        elif t == 'q':    s.sendall(str(target).encode()+b'\n'); buf = buf[i+11:]; moved = True
        elif t == 'g':    s.sendall(b'abcdefghijklmnopqrstuvwxyz\n'); buf = buf[i+13:]; moved = True
        elif t == 'd':
            nl = buf.find(b'\n', i)
            if nl == -1: break
            line = buf[i+8:nl].decode(errors='replace').strip()
            s.sendall((DECODERS[target](line)+'\n').encode()); buf = buf[nl+1:]; moved = True
```

Running it clears levels 0–7 and prints the flag.

![Beating level 7 and the flag](../../images/never-ending-crypto-1.png)

## Flag

`TUCTF{w0w_wh4t_4_g4m3_0f_n3c}`

## What I learned

For timed network crypto you have to automate the whole loop — read, decrypt,
reply — instead of solving by hand. Layered ciphers are undone in reverse order
(strip the outermost first). And a demo that maps A–Z to a scrambled alphabet is a
tell for a **transposition**, not a substitution. When the alphabet or Morse table
itself is custom (level 7), you can recover it empirically by feeding known inputs
(all `A`s, all `B`s, …) and reading the outputs.
