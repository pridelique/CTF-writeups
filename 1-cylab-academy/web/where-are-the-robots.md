# where are the robots — CyLab Academy (Web, Easy)

## Challenge
A plain web page. The name points to the `robots.txt` file.

## Approach
`robots.txt` tells search engines which pages not to show. But it also lists those hidden pages to anyone who opens the file.

## Solution
1. I added `/robots.txt` to the site URL and opened it.
2. It showed a `Disallow` line with a hidden page path.
3. I went to that hidden path -> the flag was there.

![The robots.txt file showing a disallowed path](../../images/robots-1.png)
![The hidden page with the flag](../../images/robots-2.png)

## Flag
`academy{...}`

## What I learned
`robots.txt` is not security. It only asks search engines to skip pages, but it shows those pages to everyone. Hiding a path is not the same as protecting it - you need a real login or permission check. (Same idea as the unprotected `/api/checkout` route I found in my web app audit.)