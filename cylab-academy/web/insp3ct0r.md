# Insp3ct0r — CyLab Academy (Web, Easy)

## Challenge
A normal web page. The name tells you to inspect the page's code.

## Approach
A browser downloads all the page code - HTML, CSS, and JavaScript - so anyone can read it. The flag is cut into 3 parts, one in each file.

## Solution
1. **HTML**: I pressed `Ctrl+U` to see the source. The first part was there.
2. **CSS**: I opened the linked `.css` file -> second part.
3. **JavaScript**: I opened the linked `.js` file -> third part.

Then I joined the 3 parts into the full flag.

## Flag
`academy{...}`

## What I learned
All front-end code (HTML, CSS, JS) is sent to the browser, so the user can read it. Never put secret data in client-side code, because anyone can open and see it.