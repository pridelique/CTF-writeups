# GET aHEAD — CyLab Academy (Web, Easy)

## Challenge
A web page. The name plays with the HTTP methods GET and HEAD.

## Approach
HTTP has more methods than just GET. **HEAD** works like GET but only returns the response headers, not the page body. A server can answer each method in a different way. Here the flag is hidden in a response header when you use HEAD.

## Solution
I changed the request method to **HEAD**, sent it, and read the response headers. The flag was in one of the headers.
- Burp Repeater: change `GET` to `HEAD` and send, or
- Terminal: `curl -I <url>` (the `-I` flag sends HEAD and shows the headers)

![The HEAD response with the flag in a header](../../images/get-ahead.png)

## Flag
`academy{...}`

## What I learned
Trying different HTTP methods (HEAD, POST, PUT, OPTIONS) is a simple way to test a site. A server may give different data or act in a different way for each method, so it is worth testing more than just GET.