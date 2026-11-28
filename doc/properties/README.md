# Property sheets

A property is a sentence about what a function does that the library is willing to be held to. Each has a
**sheet** here and one or more **checks** in `tests/`, joined by an ID that never changes (`SCAL-BITS-005`).

```
### SCAL-BITS-005 — `nextUp` and `nextDown` step to the adjacent float

- **Statement:** what is claimed, in symbols where there are any.
- **Domain:** the inputs it is claimed for.
- **Contract:** exact / rounded IEEE / bounded error (with the bound) / conditional on conditioning.
- **Level:** Proven | Derived | Tested | Empirical | Assumed
- **Check:** the function in tests/ that checks it.
```

## Levels

| Level | Means |
|---|---|
| **Proven** | A formal or analytic proof, reviewed. *No sheet is at this level yet: the repository has no reviewed proof.* |
| **Derived** | Follows from a known result with its hypotheses stated; the sheet names the result. |
| **Tested** | Checked numerically on the listed cases and on random draws, with no general proof. |
| **Empirical** | Measured over a bounded domain; the sheet gives the domain and the measured bound. |
| **Assumed** | A design hypothesis not yet demonstrated. |

A test is not a proof, and a sheet that is only **Tested** says so. An identity that holds for the real
numbers (`dot(a, b) = dot(b, a)`) is a different property from the one a float computation satisfies (it holds
exactly for `dot` as written, but `(a + b) + c = a + (b + c)` does not); the sheet states which.

## What the checker enforces

`tools/check_properties.py` fails when

- a sheet has no check, or a check names an ID with no sheet;
- a function's `Property:` doc line names an ID with no sheet;
- two sheets share an ID, or a sheet has no valid **Level**.

IDs are `FAMILY-TOPIC-NNN`. They are never reused: a retired property keeps its sheet, marked **Retired**, so a
reference in an old changelog still resolves.
