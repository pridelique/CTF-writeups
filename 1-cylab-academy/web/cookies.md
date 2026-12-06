# Cookies — CyLab Academy (Web, Easy)

## Challenge

A page with a search box. When you type a cookie name (like "snickerdoodle"), it shows "I love snickerdoodle cookies!". The page saves your choice in a cookie, and the cookie value is a **number**.

## Approach

The page decides what to show from the number in the cookie. A cookie is on the client side, so I can change it to any number myself - even numbers the search box does not offer. One special number shows the flag.

- I was stuck sending the POST and getting 302 every time, before I realised the page renders on the GET after the redirect.

## Solution

1. I saw that the page stores the choice in a cookie called `name`, with a number value (default `-1`).
2. I caught the request in Burp and sent it to **Intruder**, with the cookie number as the payload.
3. Intruder sent many numbers (0, 1, 2, …). I checked the responses, and one of them had the flag.

## Flag

`academy{...}`

## What I learned

The server trusted a number that the client controls. Cookies live on the client and can be changed to anything, so a site must never trust them for important logic. A safe app keeps things like the user role in a signed or encrypted token that the client cannot change (same idea as my web app audit).
