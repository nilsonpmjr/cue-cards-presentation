# Fictional example

The following illustrates the two separate deliverables for a fictional security review. The headings describe the files; they are not a rigid template.

## `cue-cards.md`

### Slide 4 — Access control finding

- A signed-in user accessed another account's sample record.
- Observed in a controlled test; scope limited to the tested endpoint.
- Prioritize server-side authorization checks.

## `preparation-guide.md`

### Access control finding

- **Evidence:** The test report describes access to a sample record belonging to a different test account. Source: `fictional-report.md`, “Access control”.
- **What to verify:** Confirm with the assessor whether related endpoints were tested before making claims about broader exposure.
- **Possible question:** “Does this affect all records?” Answer only within the tested scope; offer to check the remaining endpoints.
