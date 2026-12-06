# More SQLi — CyLab Academy (Web, Medium)

## Challenge
A website with a login page. The goal is to use SQL injection to get past the
login and then read the flag from the database.

## Approach
When I typed random text in the login form, the site printed the SQL query it
runs:

```sql
SELECT id FROM users WHERE password = '<password>' AND username = '<username>'
```

This is a big hint. My input goes straight into the query inside single quotes,
so I can break out of the quotes and change the query. I noticed the **password**
field comes first in the `WHERE`, so if I inject there and add a comment, I can
remove the username check completely.

## Solution
**Step 1 — Bypass the login.**
I put a normal value in username and this payload in the **password** field:

```
' OR 1=1-- -
```

The query became:

```sql
SELECT id FROM users WHERE password = '' OR 1=1-- -' AND username = 'admin'
```

`-- -` turns the rest of the line into a comment, so the check becomes
`password = '' OR 1=1`, which is always true. The login succeeded and took me to
a "Search Office" page.

**Step 2 — Use UNION on the search page.**
The search page shows a table with three columns: City, Address, Phone. That
means the search query returns **three** columns, so my `UNION SELECT` also needs
three columns. The flag is stored in a table called `more_table`, in a column
called `flag`. I put the flag in the second position so it would appear in the
Address column:

```
' UNION SELECT 1,flag,3 FROM more_table-- -
```

The flag appeared in the results table, in the Address column.

![The UNION payload showing the flag in the results table](../../images/more-sqli.png)

## Flag
`academy{...}`

## What I learned
This challenge is a clear example of why SQL injection is dangerous. Two mistakes
made it possible:

1. **User input is put directly into the SQL query.** The fix is **prepared
   statements** (parameterized queries), where the input is sent separately from
   the query and can never change its structure. This is the single most
   important defense.
2. **The app printed the raw SQL query.** Showing the query (or detailed database
   errors) gives an attacker a free map of how to build the injection. Error and
   debug details should never be shown to users.

A UNION-based injection works when the page displays the query results in a table:
you match the number of columns, then replace one of them with the data you want
to steal. This is the same technique and the same fix I checked for in my own web
app audit — every database call must use parameters, never string building.
