# AI-assisted estimate reconciliation

[**Try the interactive review**](https://milanminott.github.io/ai-document-reconciliation/) · [Highlighted shop estimate (PDF)](./shop-estimate.pdf) · [Supplement report (PDF)](./supplement-reconciliation.pdf)

A repair shop requested $1,246. The insurer’s first estimate came to $736. **Would you ask for the full $510 difference?**

I built this fictional example to show how an estimator can catch a missing part while avoiding a request for work the insurer already approved.

## Follow the money on repair R-1042

| Document | What changed | Approved to date |
| --- | --- | ---: |
| Original estimate | Initial insurer approval | $736 |
| Supplement 1 | The revised total includes the original approval plus $184 for paint work, a scan and an absorber | $920 |
| Supplement 2 | The insurer added $12 for installation labor | $932 |

That leaves **$314 to review**. The estimator can follow up on $296 and hold $18 until the shop confirms whether the paint allowance already covers a color test.

Open **line 04**. The shop calls the part a rear sensor harness. The insurer calls it a loom. That sounds like a match, but the insurer allowed only $12 for fitting it. The $185 part and another $24 of labor still need review.

Select **What if?** to approve the part and see why $129 remains. Then decide how to handle the color test on **line 09** and print the revised report. The PDFs show the original case.

## How the shop uses it

As an independent AI automation consultant, I worked with a high-volume collision center that performs ADAS calibration in-house and participates in direct repair programs for Allstate, GEICO, Progressive and other insurers. Other repair shops have since adopted the workflow.

I wrote and tested instructions for comparing uploaded estimates, invoices, parts records and prior approvals. The challenge was matching the same work across different descriptions and line numbers in CCC ONE and Mitchell. I checked the flagged items against manual reviews and refined the instructions to catch partial approvals and avoid double counting.

The estimator checks the source documents and decides what to submit. A flagged difference can range from under $100 to several thousand dollars. Actual payment depends on what the documentation supports and the insurer approves.

| Shop-reported time | Before | With AI assistance |
| --- | ---: | ---: |
| Reconcile an existing file | 60–90 minutes | About 7 minutes |
| Prepare an estimate, a separate workflow | 2–4 hours | 30–45 minutes |

## How AI was used

Staff upload documents to ChatGPT for a first pass, then review the findings. The workflow uses no direct connection to either estimating system. ChatGPT also helped create the fictional records and code for this public demo. The demo runs locally in your browser with fixed sample data and accepts no customer files.

[Milan Minott](https://github.com/milanminott)
