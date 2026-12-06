# ordering — TUCTF (Forensics)

## Challenge

The challenge gives a packet capture file called `dns_stuff.pcap`. The flag is
hidden somewhere in the network traffic.

## Approach

The file is very small. It has only 5 packets, and all of them are DNS queries.
Each query asks for a strange domain like this:

```
54554354467b776f.ordering.com
```

The first part of the domain only uses 0-9 and a-f, so it looks like **hex**.
`54 55 43 54 46` is the text `TUCTF` in ASCII, so I knew the flag was split
across the subdomains, one piece in each packet.

But the domain name is "ordering", which is a hint. When I decoded the packets
in the order they appear in the file, the pieces did not make sense, because the
`}` came before the last piece. So the packets in the file are not in the right
order.

## Solution

I wrote a small Python script to read the pcap, take the subdomain from each
packet, decode it from hex, and print it with the packet's timestamp:

```python
import struct, sys
d = open(sys.argv[1], 'rb').read()
o = 24
rows = []
while o < len(d):
    s, u, l, _ = struct.unpack('<IIII', d[o:o+16])
    p = d[o+16:o+16+l]
    o += 16 + l
    q = p[54:]
    lab = q[1:1+q[0]].decode()
    rows.append((s + u / 1e6, lab, bytes.fromhex(lab).decode()))
for i, (t, lab, txt) in enumerate(rows, 1):
    print(f"{i}  {t:.6f}  {lab:<18} {txt}")
print()
print("sorted by time:")
print("".join(r[2] for r in sorted(rows)))
```

(The script skips the 24-byte pcap header, then for each packet it skips the
Ethernet, IP, UDP and DNS headers (54 bytes) to get to the first label of the
query name.)

The result:

| Packet | Time (µs) | Hex                | Text       |
| ------ | --------- | ------------------ | ---------- |
| 1      | 465361    | `54554354467b776f` | `TUCTF{wo` |
| 2      | 465954    | `775f64306e315f79` | `w_d0n1_y` |
| 3      | 466706    | `773152337340726b` | `w1R3s@rk` |
| 4      | 467104    | `7d`               | `}`        |
| 5      | 466361    | `6f335f6c3056335f` | `o3_l0V3_` |

Packet 5 has an earlier timestamp than packets 3 and 4, so it was moved out of
place. When I sort all pieces by timestamp and join them, I get the full flag.

![Decoding the hex and sorting the pieces by timestamp](../../images/ordering.png)

## Flag

`TUCTF{wow_d0n1_yo3_l0V3_w1R3s@rk}`

## What I learned

Data can be hidden inside DNS queries by putting it in the subdomain. This is a
real technique called **DNS exfiltration / tunneling**, because DNS traffic is
often allowed through firewalls. I also learned that the order of packets in a
capture file is not always the real order. The timestamp is the thing to trust,
and the challenge name is often a hint for what to look at.
