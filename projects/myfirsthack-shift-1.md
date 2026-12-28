# Project 01 — MyFirstHack SOC Shift 1 (ServiceNow)

## What I did
Triaged four live alerts (CLD-0201 to CLD-0204) in a ServiceNow queue during a MyFirstHack SOC internship shift. For each alert I read the evidence, decided true positive vs. false positive, and wrote a work note explaining the verdict.

## Verdicts
- CLD-0201 — False positive, closed. Failed sign-ins followed by a successful sign-in were a new starter mistyping their password on day one.
- CLD-0202 — True positive, closed after remediation.
- CLD-0203 — True positive, left OPEN on monitoring. A guest account with no MFA cannot be fully cleared.
- CLD-0204 — False positive, closed. The scanner ran inside an approved change window (CHG-2101); the shift brief explained the moved scan window.

## What I learned
- Read the shift brief first — approved changes explain "suspicious" activity.
- A true positive doesn't always mean close it; monitoring is a valid outcome.
- The hypothesis box is for if-malicious / if-benign reasoning, not action steps.
