# Roast of the Month — TUCTF (Web)

## Challenge

A coffee-shop website (`roast-of-the-month.tuctf.com`) with public recipes and a
community reviews section. One recipe is hidden; the flag is attached to it.

## Approach

Each recipe is addressed by a hard-to-guess **UUID**
(e.g. `b7a12f3a-1111-4444-8888-111111111111`), so you cannot simply enumerate
recipes. But the **reviews** use small sequential integer IDs (`/review/<int>`),
and a review page shows which recipe it belongs to — including the recipe's UUID.

That is an **IDOR**: enumerate the integer review IDs, and the reviews leak the
UUIDs of recipes you were not supposed to see, including the hidden one.

## Solution

1. Browse the public recipes and note they use UUIDs — not enumerable on their own.
2. Walk the review endpoint by integer ID (`/review/1`, `/review/2`, …).
3. A private review **`/review/7714`** referenced a hidden recipe:
   `9f4d8a7c-3333-6666-aaaa-333333333333` — "President Secret Reserve".
4. Open that recipe directly by its leaked UUID → the flag is on the page.

## Flag

`TUCTF{1d0r_want_C0ff33_anym0r3}`

## What I learned

An object is only "unguessable" if **every** path to it is unguessable. Here the
recipes used UUIDs, but a second feature (reviews) exposed those same UUIDs
through small sequential IDs. When one resource references another, check whether
the *weaker* identifier leaks the *stronger* one — access control has to cover
every reference, not just the front door.
