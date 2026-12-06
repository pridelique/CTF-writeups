# Caesar — CyLab Academy (Crypto, Easy)

## Challenge
A secret message of shifted letters, but I do not know how many steps each letter was moved.

## Approach
A Caesar cipher moves every letter by the same number of steps, but the number is unknown (ROT13 always uses 13; Caesar can use any number). There are only 25 possible shifts, so I can try them all.

## Solution
I put the message into **CyberChef** and used the ROT13 tool, changing the shift amount from 1 to 25. I checked each result, and the one with shift **19** was readable - that gave the flag.

![Trying each Caesar shift in CyberChef until shift 19 is readable](../../images/caesar.png)

## Flag
`academy{...}`

## What I learned
Caesar has only 25 possible keys, so I can try every one in a few seconds. A small number of keys means weak security. Strong encryption needs so many keys that trying them all is impossible.