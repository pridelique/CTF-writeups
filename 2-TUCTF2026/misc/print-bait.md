# Print Bait Ooh Ha Ha! — TUCTF (Miscellaneous)

## Challenge

> An employee at a Fortune 100 company has been visiting the 3D-printing lounge.
> Security thinks they are an insider threat exfiltrating secrets to a competitor.
> Find out what this employee was doing on one of the identified printers.

`nc chal.tuctf.com 30003`. Sending `start` returns `echo: Marlin 2.1.2` — it is a
**Marlin 3D-printer firmware** console that speaks **G-code**.

## Approach

You talk to the printer with G-code / M-code commands, like a real printer over
serial. The secret is not a text file — it is **a print job**: the employee
hid data as objects whose toolpath "draws" text when printed.

- `M20` lists the files on the SD card. Three look like fake project files:
  `PROJ_HAILMARY_REV_15c.GCO`, `PROJ_ELROND_v3.GCO`, `HSG_ENCL_v3_FINAL.GCO`
  (the others — `3dbenchy`, `Wrench`, `rocky` — are normal test prints).
- Each suspicious file's header shows a tiny, flat object (e.g. ~45 mm wide but
  only ~5 mm tall, 2–3 mm high). That shape is not a part — it is **letters drawn
  on the bed**.

So the plan is: dump each file's G-code, then plot the extrusion moves of the
first layer to read the text.

## Solution

**1. List and select files** in the Marlin console:

```
start
M20                               # list SD files
M23 PROJ_ELROND_v3.GCO            # select a file
M24                               # "print" it -> streams the G-code
```

**2. Capture the streamed G-code** with a small socket client (select with `M23`,
start with `M24`, save everything that streams back), then **plot the layer-0
extrusion moves** (`G1 X.. Y.. E..` where `E` increases) with matplotlib. The
toolpath spells each file's text:

- `HSG_ENCL_v3_FINAL` → `tuctf{`
- `PROJ_ELROND_v3` → `r3DW1r3_r360117`
- `PROJ_HAILMARY_REV_15c` → `H_Pr1N7}`

(Each one is just thin lines of plastic laid out on the bed in the shape of the
characters above — printing the object literally writes the text.)

**3. Assemble the pieces.** Concatenated, they read
`tuctf{` + `r3DW1r3_r360117` + `H_Pr1N7}`. The trick is that the leading `H` of the
last piece joins the previous one: `r360117H` decodes to **REGOLITH**. In leet:

- `r3DW1r3` = **REDWIRE** (the competitor — a real space-manufacturing company)
- `r360117H` = **REGOLITH** (moon/Mars dust, used in in-space 3D printing)
- `Pr1N7` = **PRINT**

So the flag reads *redwire_regolith_print* — the insider was leaking regolith
3D-printing tech to Redwire.

Note: this challenge's flag prefix is lowercase **`tuctf{`**, not `TUCTF{`.

## Flag

`tuctf{r3DW1r3_r360117H_Pr1N7}`

## What I learned

Data can be exfiltrated as the **geometry of a print**, with no text file to
catch. A Marlin printer is just a G-code interpreter you can drive over the
network (`M20` to list, `M23`/`M24` to read a file), and plotting the extrusion
path of `G1 X Y E` moves turns a "print job" back into readable text. Also: always
check the flag's exact case — the lowercase `tuctf{` cost me several wrong
submissions.
