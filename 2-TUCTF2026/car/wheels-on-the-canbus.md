# The Wheels on the (CAN)Bus — TUCTF (Car)

## Challenge

`nc chal.tuctf.com 30004` opens a **TUCTF vehicle test bench** — a simulated car
CAN bus you drive from a text console (cansend notation `ID#DATA`). Two hints:

> I wonder if there is a way to scan for hidden ECUs?

> OSI model bytes again. How would you encapsulate messages on the CANBUS longer
> than 8 bytes?

![The CAN test bench and commands](../../images/wheels-on-the-canbus-1.png)

## Approach

Two automotive concepts, one per hint:

1. **Find hidden ECUs.** Diagnostic requests go to IDs `0x7E0–0x7E7` (or the
   `0x7DF` broadcast), and each ECU answers at request+8 (`0x7E8–0x7EF`). An OBD
   mode-01 broadcast only woke two ECUs (`7E8`, `7E9`). The hidden ones answer to
   **UDS** but not OBD, so I scanned the diagnostic range with a UDS request.

2. **Messages longer than 8 bytes = ISO-TP (ISO 15765-2).** A CAN frame holds only
   8 data bytes, so a long reply (the flag) is split into a **First Frame** + many
   **Consecutive Frames**, and the receiver must send a **Flow Control** frame
   (`30 00 00`) for the rest to be sent. That is the "encapsulation" the hint means.

## Solution

**1. Scan for ECUs** — send UDS `DiagnosticSessionControl` (`10 01`, as an ISO-TP
single frame `02 10 01`) to every ID in `0x700–0x7FF` and watch who answers:

```
# in the console, e.g.:
send 7E0#0210010000000000
...
```

Beyond the OBD pair, two **hidden ECUs** replied: request `7E2 → 7EA` and
`7E3 → 7EB`.

**2. Read the flag over ISO-TP.** `ReadDataByIdentifier` (`22 F1 A0`) on `7E3`
returned a response longer than 8 bytes, so it came as a First Frame; I sent the
Flow Control frame and reassembled the Consecutive Frames. A small client handles
the whole handshake:

```python
import socket, re

s = socket.create_connection(('chal.tuctf.com', 30004)); s.settimeout(0.4)
FRAME = re.compile(r'\)\s+([0-9A-Fa-f]{3})\s+\[(\d+)\]\s+([0-9A-Fa-f ]+)')

def drain():
    b = b''
    while True:
        try: d = s.recv(4096)
        except socket.timeout: break
        if not d: break
        b += d
    return b.decode(errors='replace')

def cmd(c): s.sendall((c+'\n').encode()); return drain()
def frames(out, want):
    return [[int(x,16) for x in d.split()] for cid,n,d in FRAME.findall(out) if cid.upper()==want]
def mkframe(rid, bts):
    return 'send %03X#%s' % (rid, (''.join('%02X'%b for b in bts)+'00'*8)[:16])

def read_did(req, did):
    resp = '%03X' % (req + 8)
    cmd(mkframe(req, [0x10, 0x03]))                        # extended session
    buf = frames(cmd(mkframe(req, [0x03,0x22,did>>8,did&0xFF])), resp)
    for _ in range(15):
        if any((f[0] & 0xF0) in (0x00,0x10) for f in buf): break
        buf += frames(cmd('wait 200'), resp)
    first = next(f for f in buf if (f[0] & 0xF0) in (0x00,0x10))
    if (first[0] & 0xF0) == 0x00:                          # single frame
        return bytes(first[1:1+(first[0] & 0x0F)])
    total = ((first[0] & 0x0F) << 8) | first[1]            # first frame
    data = bytes(first[2:8])
    buf += frames(cmd(mkframe(req, [0x30,0x00,0x00])), resp)   # Flow Control -> send rest
    for f in buf[buf.index(first)+1:]:
        if (f[0] & 0xF0) == 0x20: data += bytes(f[1:8])    # consecutive frames
    while len(data) < total:
        for f in frames(cmd('wait 200'), resp):
            if (f[0] & 0xF0) == 0x20: data += bytes(f[1:8])
    return data[:total]

print(read_did(0x7E3, 0xF1A0))      # 62 F1 A0 <flag...>
```

The reassembled payload is `62 F1 A0` (positive ReadDataByIdentifier response)
followed by the flag in ASCII.

![Scanning ECUs and reading the flag over ISO-TP](../../images/wheels-on-the-canbus-2.png)

## Flag

`TUCTF{th3_wh33l5_g0_r0und_and_r0und}`

## What I learned

Real car hacking in two steps: **ECU discovery** (iterate diagnostic IDs with a
UDS request and watch request+8 for replies — some ECUs answer UDS but not OBD, so
they stay "hidden" from a plain OBD scan) and **ISO-TP**, the transport layer that
carries UDS messages bigger than 8 bytes. The key detail is the **Flow Control**
frame (`30 00 00`): without sending it, the ECU never streams the Consecutive
Frames, so you only ever see the first 6 bytes of the flag.
