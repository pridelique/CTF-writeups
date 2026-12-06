# magic star — TUCTF (Forensics)

## Challenge

The challenge gives an image called `your_did_it.jpg`. When I tried to open it,
it did not show a picture.

## Approach

The name "magic star" points to **magic bytes**. These are the first few bytes of
a file that tell programs what type of file it is. Some common ones:

| File type | Magic bytes               |
| --------- | ------------------------- |
| PNG       | `89 50 4E 47 0D 0A 1A 0A` |
| JPG       | `FF D8 FF`                |
| GIF       | `47 49 46 38`             |

I was on Windows, so I used PowerShell's `Format-Hex` to look at the start of the
file:

```powershell
Format-Hex "C:\Users\USER\Downloads\your_did_it.jpg" | Select-Object -First 3
```

![The first bytes of the file in Format-Hex](../../images/magic-star-1.png)

The file starts with `FF D8 FF E0`, which is a JPG header. But the rest does not
look like a JPG at all:

- the next bytes are `0D 0A 1A 0A`, which is the second half of the **PNG**
  signature
- right after that there is `IHDR` and later `sRGB`, which are **PNG chunks**

So the file is really a PNG. Someone replaced the first 4 bytes with a JPG header
to break it.

## Solution

I changed the first 4 bytes back to the PNG signature (`89 50 4E 47`) and saved
the result as a new `.png` file:

```powershell
$b = [IO.File]::ReadAllBytes("C:\Users\USER\Downloads\your_did_it.jpg")
$b[0]=0x89; $b[1]=0x50; $b[2]=0x4E; $b[3]=0x47
[IO.File]::WriteAllBytes("C:\Users\USER\Downloads\fixed.png", $b)
Start-Process "C:\Users\USER\Downloads\fixed.png"
```

After the fix the image opened normally. It is a yellow star with the flag written
on it.

![The fixed image showing the star and the flag](../../images/magic-star-2.png)

## Flag

`TUCTF{m@g1c_byt3s}`

## What I learned

Programs decide the file type from the magic bytes, not from the file extension.
If the header is broken, the file will not open, even when the rest of the data
is fine. When a forensics file does not open or looks strange, the first thing to
check is the hex at the start of the file. Also, `IHDR`, `sRGB` and `IEND` are
easy ways to spot a PNG even when its header is changed.
