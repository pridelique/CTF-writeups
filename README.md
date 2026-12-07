# CTF Writeups

My solutions to Capture The Flag (CTF) challenges, from competitions and from
practice labs.

A **CTF** is a security competition. Each challenge hides a secret string called a
**flag** (for example `TUCTF{...}`). You find the flag by solving a security
problem, such as breaking a weak cipher, finding a bug in a website, or recovering
data from a damaged file. Each flag gives points.

Every writeup explains how I solved the challenge and what I learned from it. I
write them so that a reader who did not play the challenge can still follow each
step.

## Competition results

| Event                           | Date              | Team             | Rank     | Points | Certificate                         |
| ------------------------------- | ----------------- | ---------------- | -------- | ------ | ----------------------------------- |
| [TUCTF 2026](https://tuctf.com) | 4-6 December 2026 | Infinite Loopers | 54 / 748 | 1225   | [View](certificates/tuctf-2026.pdf) |

## Contents

### 1. CyLab Academy and picoGym (practice labs)

Easy and medium practice challenges. They helped me learn the basics of each
category before I joined a real competition.

| Category  | Challenge                                                           | Level  |
| --------- | ------------------------------------------------------------------- | ------ |
| Web       | [Cookies](1-cylab-academy/web/cookies.md)                           | Easy   |
| Web       | [GET aHEAD](1-cylab-academy/web/get-ahead.md)                       | Easy   |
| Web       | [Insp3ct0r](1-cylab-academy/web/insp3ct0r.md)                       | Easy   |
| Web       | [Local Authority](1-cylab-academy/web/local-authority.md)           | Easy   |
| Web       | [where are the robots](1-cylab-academy/web/where-are-the-robots.md) | Easy   |
| Web       | [Java Code Analysis!?!](1-cylab-academy/web/java-code-analysis.md)  | Medium |
| Web       | [More SQLi](1-cylab-academy/web/more-sqli.md)                       | Medium |
| Web       | [Trickster](1-cylab-academy/web/trickster.md)                       | Medium |
| Crypto    | [Caesar](1-cylab-academy/crypto/caesar.md)                          | Easy   |
| Crypto    | [Mod 26](1-cylab-academy/crypto/mod-26.md)                          | Easy   |
| Crypto    | [The Numbers](1-cylab-academy/crypto/the-numbers.md)                | Easy   |
| Forensics | [information](1-cylab-academy/forensics/information.md)             | Easy   |
| General   | [Obedient Cat](1-cylab-academy/general/obedient-cat.md)             | Easy   |
| Pwn       | [buffer overflow 0](1-cylab-academy/pwn/buffer-overflow-0.md)       | Easy   |
| Pwn       | [buffer overflow 1](1-cylab-academy/pwn/buffer-overflow-1.md)       | Medium |
| Pwn       | [format string 0](1-cylab-academy/pwn/format-string-0.md)           | Easy   |

### 2. TUCTF 2026 (competition)

TUCTF is a yearly online CTF run by students at the University of Tulsa. These
are the 13 challenges I wrote up, across five categories.

| Category     | Challenge                                                                       |
| ------------ | ------------------------------------------------------------------------------- |
| Web          | [MedGraph: Reloaded](2-TUCTF2026/web/medgraph-reloaded.md)                      |
| Web          | [Roast of the Month](2-TUCTF2026/web/roast-of-the-month.md)                     |
| Web          | [SuperSync](2-TUCTF2026/web/supersync.md)                                       |
| Forensics    | [Capture the Wrapped](2-TUCTF2026/forensics/capture-the-wrapped.md)             |
| Forensics    | [Crumb Trail](2-TUCTF2026/forensics/crumb-trail.md)                             |
| Forensics    | [Dangling Flags](2-TUCTF2026/forensics/dangling-flags.md)                       |
| Forensics    | [Faulty Archive](2-TUCTF2026/forensics/faulty-archive.md)                       |
| Forensics    | [magic star](2-TUCTF2026/forensics/magic-star.md)                               |
| Forensics    | [ordering](2-TUCTF2026/forensics/ordering.md)                                   |
| Cryptography | [Never Ending Crypto: Forever](2-TUCTF2026/cryptography/never-ending-crypto.md) |
| Cryptography | [notplayingfair](2-TUCTF2026/cryptography/notplayingfair.md)                    |
| Car          | [The Wheels on the (CAN)Bus](2-TUCTF2026/car/wheels-on-the-canbus.md)           |
| Misc         | [Print Bait Ooh Ha Ha!](2-TUCTF2026/misc/print-bait.md)                         |

## What the categories mean

- **Web** - find bugs in a website, such as SQL injection or a cookie the server
  trusts too much.
- **Crypto / Cryptography** - break or reverse a weak way of hiding a message.
- **Forensics** - recover hidden or damaged data from files, images or network
  captures.
- **Pwn** (binary exploitation) - make a program do something it was not built to
  do, for example by writing past the end of a memory buffer.
- **Car** - attack systems used inside vehicles, such as the CAN bus (the network
  that lets the parts of a car talk to each other).
- **General / Misc** - challenges that do not fit one category.

## How each writeup is organized

Every writeup has the same parts:

1. **Challenge** - what the challenge gives you.
2. **Approach** - how I thought about the problem, including wrong turns.
3. **Solution** - the exact steps, commands and screenshots.
4. **What I learned** - the key idea, and how it connects to real-world security.

Screenshots are in the [`images/`](images) folder.

## Tools

Burp Suite, CyberChef, Python (including pwntools, a library for exploiting
programs), PowerShell `Format-Hex`, `strings` and `curl`.

## Related repositories

- [Security-Notes](https://github.com/pridelique/Security-Notes) - my study
  notes on the topics behind these challenges.
- [Security-Assessments](https://github.com/pridelique/Security-Assessments) -
  security audits of real web applications, where I use the same skills on real
  code.

## Disclaimer

Every challenge here was built to be attacked, inside a competition or a practice
lab. These writeups are for learning only. Do not use these techniques on a system
you do not own or do not have permission to test.
