# SuperSync — TUCTF (Web)

## Challenge

`supersync.tuctf.com`, a SaaS-style site. The front page links (`/about`, `/news`)
are mostly decoys. A news post ("October Infrastructure Update") talks about new
**request replay capabilities** and **troubleshooting workflows**. The flag lives
in an organizer's private dashboard.

## Approach

The "replay / troubleshooting" wording points at an internal support tool that
stores captured requests. Two findings chain together:

1. **Hidden structure in the CSS.** `/static/css/style.css` has leftover comments:
   `/* Login */`, `/* Dashboard */`, and crucially **`/* Replay console */`**.
2. **An unauthenticated internal page.** Probing paths found
   **`/support/replay`**, which opens with **no login** even though it says
   *"Internal use by support engineering"* — a Broken Access Control. It lists
   support tickets with their "captured request sequences".

## Solution

1. Open `/support/replay` (no auth) and read the tickets.
2. Open ticket **#4418** ("Conference dashboard inaccessible", reporter
   `organizer_jane`). It stores her real requests, including:

   ```http
   GET /organizer/dashboard HTTP/1.1
   Cookie: summit_session=CONF-4bd8f7-29f1c8      ← live session cookie, not redacted
   ```

   The password is `[REDACTED]`, but the **session cookie is not** — so I do not
   need her password at all.
3. Set that cookie for myself and open `/organizer/dashboard` → logged in as
   `organizer_jane`. The flag is in **Organizer Notes → pinned internal note**.

## Flag

`TUCTF{D0yousupp0rtr0b0t$}`

## What I learned

Two mistakes stacked into a full account takeover:

- an internal support/replay console reachable without authentication (Broken
  Access Control), and
- a troubleshooting tool that stored **live session cookies** in its records.

A captured request is as sensitive as the credentials inside it. Debug/replay
tooling must require staff auth *and* strip secrets like `Cookie` and `Authorization`
headers before saving anything.
