# Dangling Flags — TUCTF (Forensics)

## Challenge

We get `snackbot.tar.gz`, which extracts to a git repository. The real flag is
not in the working files or in the normal commit history.

## Approach

The name "Dangling Flags" points at **dangling git objects** — commits that are
no longer reachable from any branch or tag. When history is rewritten (rebase,
reset, amend), the old commits are unlinked from the branch but their objects
stay in `.git/objects` until garbage collection removes them.

`git log --all` does not show them, but `git fsck --unreachable` lists every
object that nothing points to.

## Solution

```bash
tar xzf snackbot.tar.gz
cd snackbot

# list unreachable (dangling) objects
git fsck --unreachable --no-reflogs

# inspect each dangling commit
for c in 80fe9e7 84f16a0 36d61bc; do
    echo "=== $c"
    git show "$c"
done
```

There were three dangling commits:

- `80fe9e7` — message *"oops left the real flag in here: TUCTF{...}"* → the **real flag**
- `84f16a0` — `flag{r0t4t3d_2019_...}` → a decoy (wrong format, not `TUCTF{}`)
- `36d61bc` — fake credentials, the text literally says "not the flag"

## Flag

`TUCTF{y0u_f0und_th3_d4ngl1ng_c0mm1t}`

## What I learned

Deleting a commit from history does **not** delete its data. The objects live on
in `.git/objects` and can be recovered with `git fsck --unreachable` or
`git reflog`. For forensics on any git repo, those two commands should be the
first thing you run — secrets are often "removed" by a rewrite that never actually
erased them.
