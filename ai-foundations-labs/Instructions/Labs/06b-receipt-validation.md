---
lab:
  module: 'Module 6'
  title: Check Client X receipts in Microsoft Foundry
  description: Run the Receipt analyzer and test order checks in the Foundry model playground.
  level: 200
  duration: 30 minutes
  islab: true
  primarytopics:
    - Microsoft Foundry
    - Information extraction
---

# Check Client X receipts in Microsoft Foundry

In this hands-on lab, you'll run the Receipt analyzer on three customer receipts, then check the receipt images against Client X orders in the Foundry model playground. You'll compare the two outputs and see how the chat handles an amount mismatch and a duplicate.

This lab takes approximately **30 minutes**. Do all the work in Microsoft Foundry. There is no separate document to create.

## Before you start

You need:

- Your `clientops-<yourname>` project and its `gpt-5.4-mini` deployment.
- The images from **[06 Receipts.zip](../../Data/06%20Receipts.zip)**. If you downloaded and extracted them in Lab 06a, use those files.
- Completion of [Get started with information extraction](06a-content-understanding.md), which introduces OCR, Layout and the Receipt analyzer.

If you can't deploy the models required by the Receipt analyzer, use **OCR (Read)** to inspect the receipt text. You can still complete the model playground activity with the receipt images.

## Run the Receipt analyzer

1. In Microsoft Foundry, open your `clientops-<yourname>` project. Select **Build**, then **Services**, then **Document Intelligence and Content Understanding**.
2. Select **Procurement**, then **Receipt**.
3. Upload **R01_kettle.png** and run the analysis. In **Fields**, inspect the merchant, date, total and item. If the analyzer doesn't show the order number, find it in **Markdown**.
4. Repeat the analysis for **R02_phone.png** and **R03_kettle_duplicate.png**. If PNG upload is not supported, use the matching PDF.

If you are using OCR (Read), upload and analyze each image. Read the same values from **Markdown**.

## Check the receipt images in the model playground

1. In the navigation pane, select **Models** and open your `gpt-5.4-mini` deployment in the playground. Select **New chat**.
2. Send this message to give the model Client X's order records and checking rules:

    ```text
    You are a receipt checker for Client X. Check receipt images against these orders:
    ORD-4471: EB-220 Wireless Earbuds, INR 2499.00, order date 2026-11-20, delivery date 2026-11-24.
    ORD-5120: KT-10 Electric Kettle, INR 1899.00, order date 2026-12-02, delivery date 2026-12-09.
    ORD-6033: PH-77 Smartphone, INR 18999.00, order date 2026-12-01, delivery date 2026-12-05.

    Receipt dates use DD/MM/YYYY. For each image, read the merchant, date, order number, item and total. Check whether the order exists, the total matches, and the date matches the order or delivery date. A repeated order, date and total in this chat is a duplicate.

    Reply with the extracted fields, each check, a route, and a clause. Use "accept" with RET-02 when the values match and the receipt is not a duplicate. Use "review by associate" with CLM-03 for a mismatch or unclear required value. Use "duplicate: associate confirms" with CLM-03 for a duplicate. Never approve or reject a claim. Never guess.
    ```

3. Select **Upload image**, choose **R01_kettle.png**, and ask the model to extract and check the receipt.
4. Repeat with **R02_phone.png**, then **R03_kettle_duplicate.png**, keeping all three messages in this chat so the model can check for a duplicate.
5. Compare each response with the fields you saw in the Receipt analyzer. Check whether the model identified the R02 amount mismatch and noticed that R03 repeats R01.
6. Select **New chat**, use **Upload image** to add **R03_kettle_duplicate.png**, and ask the model to check it again. Compare its duplicate check with the earlier response. In the new chat, the model cannot see R01.

The analyzer gives structured fields and confidence. The model playground lets you test the same receipt images against business rules and earlier messages. Capstone 6 extends this workflow with four receipts, a saved agent and policy retrieval.

## Keep your resources

This lab doesn't create a new project or agent. Keep your `clientops-<yourname>` project and the `gpt-5.4-mini` deployment for Capstone 6 and the final capstone. If you deployed analyzer models, follow your facilitator's instructions about keeping them available.
