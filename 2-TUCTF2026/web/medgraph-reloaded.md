# MedGraph: Reloaded — TUCTF (Web)

## Challenge

> MedGraph is back! We patched the password leaks and rebuilt our patient portal.
> Your records stay yours. [...] Try the demo account: `Demo:TUCTF`. Find the
> internal access-verification marker in a confidential patient chart. No brute
> forcing or intensive scanning is required.

A patient portal. Log in as the demo user and read a confidential chart you are
not supposed to see.

## Approach

The name **MedGraph** hints at **GraphQL**. After logging in with `Demo:TUCTF`,
posting to `/graphql` works, and introspection reveals the schema:
`patient(id)`, `allPatients`, `doctor(id)`, `allDoctors`, and a sensitive field
on `PatientType` called **`caseNotes`**.

Top-level access control is in place: `allPatients`, `allDoctors` and
`doctor(id)` are blocked, and the `doctor` error even hints *"Use your referral
details"*. But the check only guards the **root** query — it does not re-check
**nested** fields. So I can start from my own `userData` and walk the graph
outward:

```
userData → referrals → specialist → patients → caseNotes
```

That path reaches other patients of the same doctor, with their case notes
attached. No brute forcing needed, exactly as the prompt said.

## Solution

```javascript
// POST to /graphql with this query (logged in as Demo)
`{
  userData {
    referrals {
      id reason
      specialist {
        id name department
        patients { id name age medicalHistory caseNotes }
      }
    }
  }
}`
```

Traversing the referral to the specialist's patient list returned a confidential
chart for **Morgan Vale (chart #202)**, and the marker was in that patient's
`caseNotes`.

## Flag

`TUCTF{r00t_ch3cks_d0nt_c0v3r_th3_br4nch3s}`

## What I learned

In GraphQL, authorization has to be enforced on **every resolver**, not just the
top-level query. Here the root fields were locked down, but the same data was
reachable through a nested path (`referrals.specialist.patients`) that skipped the
check — which is exactly what the flag says: *root checks don't cover the
branches*. When testing a GraphQL API, always try to reach restricted objects
indirectly through fields you *are* allowed to query.
