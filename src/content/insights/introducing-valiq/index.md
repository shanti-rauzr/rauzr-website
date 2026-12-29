---
title: "Introducing Valiq: catch what the agency would reject, before you submit"
description: "Valiq, the second agent on Rauzr Helix, checks an eCTD sequence against the validation criteria the agencies publish, explains every finding in plain words, fixes what it safely can, and hands regulatory affairs a corrected package to sign off."
date: 2026-12-29
author: Rauzr
cover: ./cover.jpg
coverAlt: "An eCTD sequence drawn as a folder tree on a teal background, with three findings beside it: a checksum rebuilt, a sequence number mismatch the agency would reject, and a file renamed to the naming rules."
---

Today we are opening Valiq to regulatory affairs teams. Valiq is the second agent on Rauzr Helix, after Dossiq. It does one job: it checks an eCTD sequence the way the agency's own validator will, before the sequence leaves your hands.

You can sign up at [pilot.valiq.rauzr.ai](https://pilot.valiq.rauzr.ai), or ask us for a session where you validate one of your own sequences with us.

### The problem Valiq is built for

Before a reviewer reads a word of science, an agency runs the submission through technical validation. Each agency publishes the criteria it applies. Some failures only produce a warning. Others stop the sequence outright, and the team has to fix it and send it again.

Most of these failures are not scientific. A sequence number in the XML that does not match the folder. A checksum that no longer matches a file. A file name with a space or a capital letter. A PDF with the wrong version, an unembedded font, or a link that points outside the dossier. A lifecycle operation that replaces a leaf that was never submitted.

Every one of them can be checked by software. Yet publishing teams often learn about them late: from a desktop validator run the night before the deadline, from a report that lists rule numbers without saying what to do, or from the agency itself.

### What Valiq does

Valiq follows the same pattern as every Rauzr Helix agent. It does the work, applies rules you can name, explains every finding, and leaves the decision to a person.

1. **Upload the sequence.** Zip the sequence folder, or a whole NeeS or non-eCTD dossier, and upload it. Valiq works out the agency, the eCTD version and the dossier type on its own. You can upload a batch of ZIPs at once.
2. **Valiq runs the agency's own checks.** It applies every rule in the agency's published validation criteria that can be checked outside the agency's systems, using the agency's official schemas, DTDs and stylesheets. On top of that it checks file integrity and checksums, inspects every PDF, compares the lifecycle with your earlier sequences, and runs CMC content checks for the dosage form.
3. **Read every finding in plain words.** Each finding names the file, the rule and why it matters, and says how to fix it. Anything the agency would reject is kept apart from warnings, so you can see at once what stops the submission.
4. **Fix and validate again.** Valiq fixes what it can change safely. It renames files to the agency's naming rules and updates every link and checksum that points to them, removes stray files, and restores the standard DTD and stylesheet files. Then it gives you a corrected eCTD. Your original upload is never changed. For anything Valiq should not touch, you upload your corrected version, and Valiq shows what was resolved, what is still open and what is new since the last run.
5. **Sign it ready for submission.** You accept any remaining warnings with a written reason and your e-signature, and mark the sequence ready. Valiq freezes that exact package for download and keeps its backbone, so the next sequence is checked against it.

### What it checks at launch

These are the rule sets Valiq checks today, counted against each agency's published criteria.

| Agency | Format | Rules Valiq checks |
|---|---|---|
| FDA | eCTD v3.2.2 | 142 of 147. The other 5 are checked only inside FDA's own systems |
| FDA | eCTD v4.0 | 147 of 147 |
| EMA | eCTD v3.2.2 | 111 of 111 |
| EMA | eCTD v4.0 | 72 of 74. 1 is advice only, 1 is checked in part |
| EMA | NeeS and VNeeS | 57 of 59. 2 are not applicable |
| PMDA | eCTD v4.0 | 351 of 362. The other 11 are checked by PMDA's own systems |
| PMDA | eCTD v3.2.2 | 46 of 48 validator messages. 2 are not applicable |
| Health Canada | eCTD | 126 of 135. The rest are informational or not applicable |
| Health Canada | Non-eCTD | 25 of 25 |
| CDSCO, ANVISA | eCTD | Beta: common eCTD checks, until their Module 1 specifications are published |

We show the rules we do not check, and why. A validator that claims 100% everywhere is telling you less than one that lists its gaps.

### What Valiq will and will not do for you

Valiq fixes only what it can change without changing meaning: names, links, checksums, stray files and standard reference files. It does not rewrite a document, change a lifecycle decision or edit a form. Those findings go to the person who owns them, with steps to fix them.

A finding the agency would reject cannot be accepted away. It is cleared only by fixing the files and validating again. A warning can be accepted, but only with a written reason and an e-signature, and that decision stays on the record.

Valiq does not submit anything to any agency. Your team decides when a sequence is ready, and your team submits it.

### Your dossiers stay yours

Submissions are confidential, so we built Valiq to keep them that way.

- **Your own Valiq address.** Each company signs in at its own address, such as yourcompany.pilot.valiq.rauzr.ai, and its accounts only work there.
- **Separated from other companies.** Every dossier, finding and report is stored apart for each company, and that separation is checked on every request.
- **Rauzr staff do not browse your submissions.** Our admin console shows how many people use Valiq and how often. It has no way to open your files, findings or reports.
- **Audit trail and e-signatures.** Every upload, fix, accepted warning and sign-off is recorded in a tamper-evident audit trail, and signatures need the signer's password.

Your RA Admin can also make agency warnings stricter or quieter for your team. Rules the agency rejects on cannot be switched off. Reports and finding exports carry your company's name, logo and footer.

### Where Valiq sits next to Dossiq

Dossiq works on the content of a dossier. It prepares CTD Module 3 for a variation and finds where R&D, QC and QA documents disagree. Valiq works on the package. It checks that the sequence you are about to send is built the way the agency's validator expects.

They answer different questions. Dossiq asks whether the documents agree with each other. Valiq asks whether the agency's validator will accept the sequence. Both follow the Helix pattern: rules find the issue, the finding says why, and a person decides.

### Try it on your own sequences

Valiq is open now. [Sign up](https://pilot.valiq.rauzr.ai) and validate a sequence, or [request a demo](/company/#demo) and we will run one of your sequences with you and go through the findings together. If you prefer email, write to contact@rauzr.ai.

Tell us which agencies and submission types matter most to you. They decide which rule sets we deepen next.
