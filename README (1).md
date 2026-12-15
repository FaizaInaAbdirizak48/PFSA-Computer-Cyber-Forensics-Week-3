# Week 3 – Correlated Activity Timeline

**Program:** Computer & Cyber Forensics Internship  
**Academy:** Pramaan Forensics Academy (PFSA)  
**Author:** Faiza Abdirizak Farah

## Project Overview

This Week 3 project examines recorded file activity and related file-inventory records. The goal is to correlate the activity records, organize events into a timeline, and consider what the available evidence can and cannot establish about the report revision process on 17 November 2026.

## Project Files

| File | Description |
|---|---|
| `timeline.csv.csv` | Correlated activity timeline containing event IDs, source rows, timestamps, account labels, actions, linked inventory records, and limitations. |
| `annotated_references.pdf` | Annotated references linking activity records A1–A8 to inventory records F1–F8. |
| `two_hypotheses.pdf` | Analysis of two possible explanations for the recorded editing activity. |

## Work Completed

- Reviewed the activity and file-inventory records.
- Matched activity records A1–A8 with linked inventory records F1–F8.
- Recorded the source rows and timestamps in a correlated timeline.
- Preserved timestamps as UTC because the source timestamps already included `Z`.
- Examined the account labels, file actions, filenames, version labels, and file sizes.
- Considered two possible explanations: expected, authorized editing activity and activity through an account whose operator or authorization is unverified.
- Documented evidence limitations and additional records needed for further verification.

## Key Findings

The reviewed records show open and save actions associated with the account labels `analyst-A` and `service-B`. The activity records are linked to corresponding inventory records. The available information is consistent with an editing workflow, but it does not independently establish who operated each account or whether every action was authorized.

A save action alone does not prove what content changed. The available records also do not independently corroborate the reported changes or establish the identity of the person or process behind `service-B`.

## Hypotheses Considered

1. **Expected editing activity:** The recorded actions may have been part of normal, authorized work.
2. **Unverified account action:** Some activity may have occurred through an account whose operator or authorization has not been verified.

The available evidence is insufficient to confirm either hypothesis.

## Further Evidence Needed

- Approved editing requests, work tickets, or authorization records.
- Login and authentication logs.
- Service-account ownership and configuration information.
- Application audit logs and endpoint/process records.
- Actual report versions or a content comparison showing what changed.

## Skills Practiced

- Digital evidence review and correlation
- Activity timeline preparation
- CSV data review
- Timestamp interpretation (UTC)
- Evidence referencing
- Hypothesis analysis
- Forensic reporting and documenting limitations

## Disclaimer

This is an educational internship exercise. Conclusions are limited to the records reviewed in this project. Account labels should not be treated as proof of an individual's identity, and the recorded actions alone do not prove authorization or intent.
