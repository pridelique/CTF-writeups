# information — CyLab Academy (Forensics, Easy)

## Challenge
The challenge gives an image. You cannot see anything useful in the picture
itself.

## Approach
The name "information" points to data *about* the file, not the picture. This is
the **metadata (EXIF)** - hidden info that every image carries, such as the
camera, the date, or the author.

## Solution
I uploaded the image to an **Online EXIF Viewer** (onlineexifviewer.com) and
looked at each field. The **License** field had a strange value that looked like
random letters. From the way it looked, I knew it was **Base64**, so I decoded it
from Base64 to get the flag.

How I knew it was Base64:
- only A-Z, a-z, 0-9 (no spaces, no strange symbols)
- the length divides by 4
- sometimes it ends with `=` or `==` (padding)

![The EXIF viewer showing the strange License field](../../images/information-1.png)
![Decoding the field from Base64 to get the flag](../../images/information-2.png)

## Flag
`academy{...}`

## What I learned
Images carry hidden metadata that EXIF tools can show. I also learned to spot Base64 from how it looks, and then decode it. Always check the "information" around a file, not just the file itself.