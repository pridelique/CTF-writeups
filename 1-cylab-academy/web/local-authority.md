# Local Authority — CyLab Academy (Web, Easy)

## Challenge
A login page. The name hints that the "authority" (the check) is **local** - done on the client side.

## Approach
If the login check runs in client-side JavaScript, then the real username and password are inside the JS file, and anyone can read them.

## Solution
1. I typed any username and password and clicked login.
2. On the next page, I looked at the source code and found a JavaScript file called `secure.js`.
3. `secure.js` held the login logic, including the correct username and password.
4. I logged in with those details -> the flag appeared.

## Flag
`academy{...}`

## What I learned
Login checks must never run on the client. JavaScript is sent to the browser, so any password or logic inside it can be read and used. This is the same type of problem as checking a rule only in the browser (which I also found in my web app audit).