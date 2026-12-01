## Why
Northwind Traders intake currently uses submitted record number and service date to find claim-like records, but identical values can return candidates from different source systems, while other requests return no match. Staff need clear lookup outcomes so they can identify records accurately without guessing, and should see only the details needed.

## What Changes
- Add a lookup for claim-like records associated with Northwind Traders requests.
- Distinguish lookup outcomes with no candidates, one candidate, and multiple candidates; do not select a record automatically.
- If record number is part of the confirmed matching rule, trim leading and trailing whitespace, compare without case sensitivity, and preserve leading zeros.
- If service date is part of the confirmed matching rule, compare its strongly typed value regardless of display format.
- Limit displayed record details to what staff need to assess the lookup result; the exact details remain to be defined.

## Non-goals
- Automatically deciding which record belongs to a request.
- Changing records or making other business decisions.
- Assuming a unique identifier or searchable index exists.
- Using real requests, records, or people; examples and tests must use synthetic data.

## Open questions
- Which exact fields make up the matching rule? The brief describes record number and service date as the current rule, but does not confirm them as the final field set.
- What information may staff see for each result, and what may they do with zero, one, or multiple candidates?
- Who uses the lookup and who resolves ambiguous matches?
- Which source systems and records does the lookup search, and who can confirm that scope?
