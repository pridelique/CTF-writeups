# The Numbers — CyLab Academy (Crypto, Easy)

## Challenge
The message is a list of numbers, and each number is between 1 and 26:
```
16 9 3 15 3 20 6 { 20 8 5 14 21 13 2 5 18 19 13 1 19 15 14 }
```

## Approach
Numbers from 1 to 26 usually mean each number is a letter's place in the alphabet (A = 1, B = 2, … Z = 26). This cipher is called **A1Z26**.

## Solution
I put the numbers into **CyberChef** (gchq.github.io/CyberChef) and used the **A1Z26 Decode** operation. It changed each number into its letter (16 -> P, 9 -> I, 3 -> C) and gave the flag.

![Decoding the numbers with A1Z26 in CyberChef](../../images/the-numbers.png)

## Flag
`picoctf{...}`

## What I learned
Look at which characters a message uses to guess the cipher. If it is only numbers from 1 to 26, it is probably a letter-to-number cipher. Find the pattern first, then decode.