# AI-Powered Estimate Reconciliation

**Applied AI | Strategy & Operations | Process Optimization**

## Project Overview

I developed this workflow as an independent AI automation consultant for a collision repair shop that also handles ADAS calibration. Other shops in the Allstate, GEICO and Progressive direct repair networks now use it.

Preparing a repair estimate used to take the shop 2–4 hours. With AI assistance, it now takes 30–45 minutes. Once an estimate is written, the team still needs to check it against invoices and prior insurance approvals. That review went from 60–90 minutes to about 7 minutes per file.

I wrote and tested structured instructions for ChatGPT to perform line-by-line comparisons, identify discrepancies, account for previously approved charges, and generate color-coded reports for estimator review.

## Business Impact

| Performance Metric | Result |
|---|---|
| Estimate preparation | 2–4 hours before, 30–45 minutes with AI assistance |
| Document review per file | 60–90 minutes before, about 7 minutes with AI assistance |
| Time saved on document review | About 53–83 minutes per file (88–92%) |
| Potential discrepancies identified | Under $100 to several thousand dollars per file |
| Adoption | Incorporated into daily operations |

The shop tracks estimate preparation and document review separately. The estimator checks each flagged item before deciding whether to request reimbursement.

## The Business Challenge

Repair estimates can contain hundreds of individual entries across multiple documents and estimating platforms, including CCC ONE and Mitchell.

Different terminology, revised estimates, overlapping labor operations, and previously approved supplements make manual reconciliation complex and time-consuming.

Overlooked discrepancies can affect revenue, administrative efficiency, and the accuracy of financial records.

## My Approach

I translated the existing manual reconciliation process into structured AI instructions designed to:

- Compare multiple estimates and approved supplements.
- Distinguish cumulative from incremental approvals.
- Recognize equivalent operations across estimating platforms.
- Identify missing parts and labor operations.
- Compare labor rates, labor hours, and refinish allowances.
- Account for overlapping and previously approved operations.
- Identify parts pricing discrepancies.
- Prevent duplicate reimbursement requests.
- Generate printable, color-coded reconciliation reports.
- Flag questionable items for human review.

I tested the workflow against manual reviews and tracked processing time and discrepancies per file.

## Sample Case Study

The following fictional example illustrates how the reconciliation process works.

### Original Financial Comparison

| Document | Amount |
|---|---:|
| Shop estimate | $1,246 |
| Original insurance estimate | $736 |
| Initial apparent difference | $510 |
| Previously approved increases | $196 |
| Latest approved amount | $932 |
| **Remaining estimate difference** | **$314** |

### Discrepancies Identified

| Description | Difference |
|---|---:|
| 🟨 Missing rear sensor harness | $185 |
| 🟧 Harness installation labor | $24 |
| 🟧 Bumper refinish labor | $30 |
| 🟧 Diagnostic scan rate | $5 |
| 🟧 Rear body panel repair | $42 |
| Parts pricing discrepancy | $10 |
| 🟧 Spray-out card requiring verification | $18 |
| **Total difference** | **$314** |

### Why This Matters

The original comparison suggested a $510 discrepancy. Reviewing previously approved supplements eliminated $196 in potential duplicate requests.

The remaining $314 consisted of $296 requiring follow-up and $18 requiring additional verification.

### Color Coding

🟨 Yellow — Missing parts

🟧 Orange — Labor and refinish discrepancies

⬜ No highlight — Previously accounted-for items

## Human Oversight and Quality Control

The estimator retains responsibility for verifying discrepancies, reviewing supporting documentation, and determining which items warrant submission.

The workflow was designed to improve efficiency while preserving professional judgment and accountability.

## Skills Demonstrated

- Applied Artificial Intelligence
- Prompt Engineering
- Business Process Analysis
- Workflow Automation
- Operational Efficiency
- Financial Reconciliation
- Quality Assurance
- Human-Computer Interaction
- Technology Adoption
- Change Management

## Broader Applications

This approach could be adapted to other document-intensive business environments, including manufacturing, robotics, industrial automation, healthcare, supply chain management, and insurance operations.

<details>
<summary>Related work in ADAS calibration</summary>

## Robotics, ADAS & Industrial Automation

The business uses the Autel MaxiSYS IA1000, a robotic ADAS calibration and wheel alignment system that automates target positioning for advanced vehicle safety systems.

Working in this environment gave me insight into how robotics, artificial intelligence, and business operations intersect within a traditional service industry.

My project focused on automating the administrative and financial processes surrounding repair operations.

### Opportunities for Further Automation

- Reconciling robotic calibration reports with repair estimates and insurance approvals.
- Identifying discrepancies between completed calibrations and documented services.
- Tracking equipment utilization and operational throughput.
- Evaluating the financial return on robotic equipment investments.
- Connecting physical automation with administrative workflows.

This experience reinforced my interest in helping small and midsized businesses adopt robotics and applied AI to improve operational efficiency and support growth.

</details>

## Confidentiality

All sample records and financial amounts in this demonstration are fictional. No confidential customer information or proprietary business documents are included.

---

**Milan Minott**

[LinkedIn](https://www.linkedin.com/in/milanminott) | [GitHub](https://github.com/milanminott)

## How AI was used

I wrote and tested the instructions ChatGPT uses to compare uploaded estimates, invoices and prior approvals. ChatGPT highlights possible differences and helps prepare a report. The estimator checks each item against the source documents and decides what to submit. ChatGPT also helped prepare the fictional example above.
