# Small Business AI Enablement

Five working prototypes for small-business operations. Each walkthrough shows a realistic task, a verified result from fictional data, and the step where a person reviews the output.

## Five demos

| Workflow | What the walkthrough shows | Explore |
| --- | --- | --- |
| Business reporting | Six weeks of sales and fulfillment. A 24.8% sales dip, a rebound, and a recurring late-order issue. | [Walkthrough](case-studies/business-reporting.md) · [Report CSV](evidence/business-reporting.csv) |
| Invoice reconciliation | A $0.75 unit-price discrepancy, a possible duplicate pair, and partial invoices that exceeded the ordered quantity when combined. | [Walkthrough](case-studies/invoice-reconciliation.md) · [Exception report CSV](evidence/invoice-reconciliation.csv) |
| Inventory analysis | Five stock items, including a 48-unit proposed reorder and an immediate shortage that calls for checking commitments. | [Walkthrough](case-studies/inventory-analysis.md) · [Inventory report CSV](evidence/inventory-analysis.csv) |
| Document processing | Two service records exported after verification. One was held for missing or inconsistent fields. | [Walkthrough](case-studies/document-processing.md) · [Approved records CSV](evidence/document-processing.csv) |
| Customer inquiry assistant | A reply backed by a store policy and a safety inquiry routed to staff. Uses rules and templates. | [Walkthrough](case-studies/customer-inquiries.md) · [Approved reply TXT](evidence/customer-inquiries.txt) |

## A closer look at weekly reporting

[![Weekly management report with key figures, sales and late-order charts, and source-linked findings for fictional data](media/business-reporting.png)](media/business-reporting.png)

The reviewer checks that the reporting period is complete, traces findings to the corresponding source rows, and approves the report before using the print or export controls.

## Evidence and project roles

Screenshots are actual browser captures. The sample files are outputs from the demonstrated workflows. The private build passed 55 unit and integration tests and 19 Chromium tests across the wider portfolio. These are synthetic verification results. Real business outcomes and staff time savings were not measured.

The project director set the scope, selected the workflows and approved synthetic data and review controls. Codex implemented and verified the prototypes. The inventory example includes a recorded Qwen 7B draft agenda, with stock calculations handled by deterministic rules.

This independent showcase provides screenshot walkthroughs and sample outputs. The application and its implementation are private.
