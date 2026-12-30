---
lab:
  module: 'Module 6'
  title: Turn receipt extractions into a checked record
  description: Normalize extracted receipt fields, compare them with order records, and route conflicts for human review.
  level: 200
  duration: 30 minutes
  islab: true
  primarytopics:
    - Microsoft Foundry
    - Information extraction
---

# Turn receipt extractions into a checked record

In this lab, you'll turn receipt fields into a validation report. You'll normalize dates and amounts, compare three receipts with Client X order records, and decide when a person needs to review the result. Capstone 6 uses the same workflow for four receipts, then adds a comparison with an agent and tests of policy retrieval.

This lab takes approximately **30 minutes**.

## Before you start

You need:

- The `clientops-<yourname>` project you used in the earlier labs.
- The receipt images from **[06 Receipts.zip](../../Data/06%20Receipts.zip)**. If you downloaded and extracted them in Lab 06a, use the same files.
- A place to record your validation report. You can copy the table in this page into a document or spreadsheet.

Complete [Get started with information extraction](06a-content-understanding.md) first. It introduces OCR, Layout and the Receipt analyzer. If the Receipt analyzer asks you to deploy models and you don't have permission, use **OCR (Read)** to read the receipt fields manually and write `not available` for confidence.

## Extract the receipt fields

1. In Microsoft Foundry, open your `clientops-<yourname>` project. Select **Build**, then **Services**, then **Document Intelligence and Content Understanding**.
2. Select **Procurement** and then **Receipt**. If model deployment is available and your facilitator has approved it, deploy the models when prompted.
3. Upload **R01_kettle.png** and run the analysis. Review the **Fields** tab. If the order number is not listed as a field, read it from **Markdown**.
4. Record the merchant, order number, date as printed, total, item, and the lowest confidence shown for a required field. Keep the date exactly as printed for now.
5. Repeat for **R02_phone.png** and **R03_kettle_duplicate.png**. If PNG upload is not supported, use the matching PDF.

If you are using OCR (Read), upload each image, run the analysis and transcribe the same fields from **Markdown**. Keep any unclear value marked as unclear; don't guess.

## Normalize and compare the values

Client X receipts use dates in **DD/MM/YYYY** format and amounts in Indian rupees (INR). For example, `05/12/2026` means **2026-12-05**. Preserve both the printed date and the normalized ISO date in your report. Record amounts as numeric INR values, for example `Rs 1,899.00` becomes `1899.00 INR`.

Use these order records for the checks:

| Order | Item | Amount (INR) | Order date | Delivery date |
|---|---|---:|---|---|
| ORD-4471 | EB-220 Wireless Earbuds | 2,499.00 | 2026-11-20 | 2026-11-24 |
| ORD-5120 | KT-10 Electric Kettle | 1,899.00 | 2026-12-02 | 2026-12-09 |
| ORD-6033 | PH-77 Smartphone | 18,999.00 | 2026-12-01 | 2026-12-05 |

Create a report with one row per receipt:

| Receipt | Order | Date as printed | Date (YYYY-MM-DD) | Receipt total (INR) | Lowest confidence | Checks and evidence | Route | Clause |
|---|---|---|---|---:|---|---|---|---|
| R01 |  |  |  |  |  |  |  |  |
| R02 |  |  |  |  |  |  |  |  |
| R03 |  |  |  |  |  |  |  |  |

For each receipt, check:

1. **Order found**: the order number exists in the table above.
2. **Amount**: the receipt total equals the order amount.
3. **Date**: the normalized receipt date matches the order date or delivery date.
4. **Duplicate**: an earlier receipt in this batch has the same order, date and amount.

Use the source field or OCR text as evidence. If a check fails, write both values in your report so an associate can see the conflict. Don't use an average, infer a missing value, or treat a low-confidence key field as certain. There is no universal confidence cutoff in this exercise: record the score and send an unclear required value for review.

## Choose a route

Apply these routing rules:

- **accept** when the order is found, the amount and date match, the key fields are clear, and the receipt is not a duplicate. Use clause `RET-02`.
- **review by associate** when a required value is unclear or a check finds a mismatch. Use clause `CLM-03` for an amount or date mismatch.
- **duplicate: associate confirms** when a receipt repeats the same order, date and amount as an earlier receipt in the batch. Use clause `CLM-03`.

The route does not approve or reject a claim. It describes the next step for the claims team.

## Compare your report with a partner or facilitator

Discuss these questions:

- Which raw values did you preserve alongside normalized values, and why?
- What evidence should an associate see when a receipt amount differs from the order?
- Why is a duplicate check different from checking whether one receipt is valid by itself?
- If confidence is low on the total but the other fields match, what should the workflow do?

Keep your validation report. In **Capstone 6**, you'll repeat the checks for four receipts, compare your decisions with `receipt-check-agent`, and test whether the knowledge base returns the right policy clause.

## Keep your resources

This lab doesn't create a new project or agent. Keep your `clientops-<yourname>` project and the `gpt-5.4-mini` deployment for Capstone 6 and the final capstone. If you deployed analyzer models, follow your facilitator's instructions about keeping them available.
