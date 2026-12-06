# Java Code Analysis!?! — CyLab Academy (Web, Medium)

## Challenge

A "bookshelf" website lets you read books depending on your role (Free, Basic,
Premium, Admin). One special book called "Flag" needs the Admin role, but my
account is only Free. The full source code is given, so I have to read the code,
find the weakness, and make myself Admin.

## Approach

After I log in, every request sends a token in the `Authorization` header. This
is a JWT (a signed login token). I decoded it and saw a field `"role": "Free"`.

The token is signed by the server so people cannot change it. The header said the
signing type is **HS256**, which uses one secret key for both signing and
checking. So if I can find that secret key, I can make my own token with
`role: Admin` and the server will believe it.

I read the files in the `security/` folder. The function that was supposed to
create a random secret was fake:

```java
private String generateRandomString(int len) {
    // not so random
    return "1234";
}
```

The secret is just `1234`.

## Solution

**Step 1 — Make an admin token.**
I put the token into token.dev, typed `1234` as the secret, and changed the role
to `Admin`. The tool signed a new valid token for me.

![Using token.dev with the secret 1234 and role changed to Admin](../../images/java-code-analysis-token.png)

**Step 2 — First problem: 403 on the book.**
With `role: Admin` I still got `403 Access denied` when I tried to download the
book. Reading the code showed why. The download check does not look at the role
in my token. It takes the `userId` from my token, finds that user in the
database, and reads their **real** role from there:

```java
boolean permissionGranted = (user.getRole().getValue() >= book.getRole().getValue());
```

My token had `userId: 1`, which is the Free user in the database. So the check
failed.

**Step 3 — Second step: change the userId.**
The setup code creates two users in order: the normal user first (`userId: 1`)
and the admin second (`userId: 2`). Because I also control `userId` in the token,
I changed it to `2`. Now the database returns the real admin, and the check
passes.

**Step 4 — Find the book and get the flag.**
I sent `GET /base/books` to list all books and find the id of the "Flag" book.

![Finding the id of the Flag book in the books list](../../images/java-code-analysis-id.png)

Then I sent `GET /base/books/pdf/<id>` with my new token. The server returned the
PDF, and the flag was inside it.

![Downloading the PDF in Repeater and reading the flag](../../images/java-code-analysis-flag.png)

## Flag

`academy{...}`

## What I learned

This challenge has two problems stacked together:

1. **Weak secret.** With HS256 the secret is the only thing that protects the
   token. A secret like `1234` means anyone can make a fake token for any user.
   A real secret must be long, random, and never written in the source code.

2. **The server trusts user input.** Most pages trusted the `role` in the token,
   but the download page trusted the `userId` and read the role from the
   database. Both values come from the token, so the attacker controls both. The
   server should never decide permissions from a value the user can change.

This is the same rule I used in my own web app audit: always check the real
logged-in user on the server, and never trust a value that came from the client.
